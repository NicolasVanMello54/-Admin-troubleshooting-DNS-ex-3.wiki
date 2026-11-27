# Troubleshooting DNS - Situation 3

- Auteur(s) : Nicolas Van Mello
- Date : 26 novembre 2026
- Exercice : Situation 3
- Usage des IAG : Utilisation d'un assistant IA (Gemini) pour la vérification de l'orthographe et la formulation des phrases.

---

## 1. Bug Report

Le directeur et les employés de l'entreprise signalent qu'ils n'arrivent plus à accéder aux services internes du domaine `woodytoys.lab`.

Pour reproduire le problème, je démarre l'ensemble des équipements du labo (`router`, `dhcp`, `resolver`, `soa`, `www`, `mail`, `direction` et `atelier`), puis je lance manuellement le service DHCP sur `dhcp` avec la commande `dhcpd -d` depuis `/etc/dhcp/` et le service DNS sur `resolver` et `soa` avec `named -g` depuis `/etc/bind/`.

![Schéma de la topologie GNS3](https://github.com/user-attachments/assets/fb03e79d-cbbb-4b90-8d8d-e0420380b3d4)

Une fois l'environnement démarré, un test depuis le poste `direction` montre que l'accès au site interne `www.woodytoys.lab` échoue immédiatement, alors qu'il devrait résoudre vers l'adresse `192.168.0.4`.

    root@direction:/# ping www.woodytoys.lab
    ping: www.woodytoys.lab: Name or service not known

---

## 2. Collecte des symptômes

Pour isoler la panne, j'ai testé les différentes couches réseau en partant du poste client.

### Couche réseau

J'ai commencé par vérifier la configuration IP attribuée par DHCP et la connectivité de base sur le poste `direction` à l'aide des commandes `ip a`, `ip route` et `ping 8.8.8.8`. Le client doit obtenir une adresse dans le sous-réseau `192.168.0.0/24`, une passerelle par défaut vers `192.168.0.254` et répondre aux pings.

Après le démarrage du service DHCP, le client reçoit bien l'adresse `192.168.0.11/24` avec la route par défaut attendue, et les pings vers le réseau local comme vers Internet passent sans perte de paquets.

    root@direction:/# ip a
    10: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UNKNOWN group default qlen 1000
        link/ether 7e:54:79:67:e4:32 brd ff:ff:ff:ff:ff:ff
        inet 192.168.0.11/24 scope global eth0
           valid_lft forever preferred_lft forever
    root@direction:/# ip route
    default via 192.168.0.254 dev eth0 metric 210
    192.168.0.0/24 dev eth0 proto kernel scope link src 192.168.0.11

Le DHCP et le routage IP fonctionnent donc correctement.

### Couche Transport

J'ai ensuite vérifié sur le serveur `resolver` (`192.168.0.2`) que le démon DNS écoutait bien sur le port 53 en TCP et en UDP avec la commande `netstat -tuln`.

    / # netstat -tuln
    Active Internet connections (only servers)
    Proto Recv-Q Send-Q Local Address           Foreign Address         State
    tcp        0      0 127.0.0.1:53            0.0.0.0:*               LISTEN
    tcp        0      0 192.168.0.2:53          0.0.0.0:*               LISTEN
    udp        0      0 192.168.0.2:53          0.0.0.0:*
    udp        0      0 127.0.0.1:53            0.0.0.0:*

![Sortie de netstat -tuln sur resolver](https://github.com/user-attachments/assets/cf26895d-482d-46f9-a0fe-606e579d90ac)

Le service `named` écoute bien sur les interfaces et les ports attendus, ce qui écarte un blocage au niveau transport.

### Couche applicative

Le problème vient donc du service DNS lui-même. J'ai d'abord contrôlé le fichier `/etc/resolv.conf` sur le client `direction` pour vérifier qu'il interrogeait le bon serveur.

    root@direction:/# cat /etc/resolv.conf
    search woodytoys.lab
    nameserver 192.168.0.2

Le poste client pointe bien vers `192.168.0.2`.

J'ai ensuite vérifié le serveur autoritaire `soa` (`192.168.0.3`), qui héberge les zones de `woodytoys.lab`. Dans sa console de démarrage via `named -g`, j'ai constaté que les zones directe et inverse se chargent sans erreur (numéro de série `2024111501`) et que le service passe bien à l'état `running`. Les quelques alertes `network unreachable` visibles dans les logs concernent uniquement des tentatives IPv6 vers les serveurs racines, ce qui est normal dans ce labo configuré uniquement en IPv4.

![Logs de démarrage named -g sur soa](https://github.com/user-attachments/assets/9097da3f-370a-4b65-9a0b-1fc9a631e366)

Le serveur `soa` étant hors de cause, j'ai testé la résolution directement sur `resolver` avec les commandes `dig google.com` et `dig www.woodytoys.lab`. Alors que la requête externe renvoie bien un statut `NOERROR`, la requête interne échoue avec un statut `NXDOMAIN` et cite `a.root-servers.net.` dans la section d'autorité.

    / # dig www.woodytoys.lab
    ;; ->>HEADER<<- opcode: QUERY, status: NXDOMAIN, id: 12855
    ;; flags: qr rd ra; QUERY: 1, ANSWER: 0, AUTHORITY: 1, ADDITIONAL: 1
    ;; AUTHORITY SECTION:
    .                       10800   IN      SOA     a.root-servers.net. nstld.verisign-grs.com. 2026112600 1800 900 604800 86400

Une capture Wireshark réalisée sur le lien entre le switch et `resolver` confirme ce comportement :

![capture wireshark](https://github.com/user-attachments/assets/822b0c2f-4ff0-413e-8f9e-80dd93b05ab9)

Sur la trame 4, le client `192.168.0.11` envoie sa requête pour `www.woodytoys.lab` à `192.168.0.2`. Sur la trame 5, le résolveur lui répond immédiatement `No such name` en citant les serveurs racines publics, sans envoyer le moindre paquet vers le serveur autoritaire `192.168.0.3`. Enfin, les logs `named -g` du résolveur montrent qu'il ne charge que les zones vides par défaut (`automatic empty zone`).

![Logs de démarrage named -g sur resolver](https://github.com/user-attachments/assets/4fe906c9-9517-4c38-9548-d5282faf4da5)

J'en déduis que le résolveur ignore l'existence du serveur autoritaire local et tente de résoudre le domaine interne sur Internet.

---

## 3. Identification et description du problème

Les tests sur les couches réseau et transport sont concluants, et le serveur autoritaire `soa` répond correctement. En revanche, les requêtes `dig` et la capture Wireshark montrent que `resolver` traite `woodytoys.lab` comme un domaine public au lieu de relayer les requêtes vers `192.168.0.3`.

En inspectant `/etc/bind/` sur `resolver`, j'ai relevé trois erreurs de configuration :
- Le fichier `/etc/bind/named.conf.local` est entièrement commenté : aucune zone de transfert (`forward`) vers `192.168.0.3` n'est déclarée.
- Le fichier principal `/etc/bind/named.conf` n'inclut pas `/etc/bind/named.conf.local`.
- La directive `dnssec-validation auto;` est activée dans `/etc/bind/named.conf`, ce qui bloque la validation d'une zone locale non signée.

        / # cat /etc/bind/named.conf
        options {
                directory "/var/cache/bind";
                allow-recursion { 192.168.0.0/24; 127.0.0.1/32; };
                listen-on { any; };
                listen-on-v6 { none; };
                pid-file "/var/run/named/named.pid";
                allow-transfer { none; };
                dnssec-validation auto;
        };

        zone "." IN {
                type hint;
                file "/usr/share/dns/root.hints";
        };
        // Il manque : include "/etc/bind/named.conf.local";

---

## 4. Proposition de solution

Pour corriger la configuration sur `resolver`, j'ai d'abord ajouté les zones de transfert directe et inverse vers `192.168.0.3` dans `/etc/bind/named.conf.local` :

    zone "woodytoys.lab" {
        type forward;
        forward only;
        forwarders { 192.168.0.3; };
    };

    zone "0.168.192.in-addr.arpa" {
        type forward;
        forward only;
        forwarders { 192.168.0.3; };
    };

J'ai ensuite modifié `/etc/bind/named.conf` pour passer `dnssec-validation` à `no` et ajouter la ligne `include "/etc/bind/named.conf.local";` à la fin du fichier. Après avoir vérifié la syntaxe avec `named-checkconf` et relancé `named -g`, j'ai retesté la résolution depuis le poste `direction`.

Les requêtes directes (`dig www.woodytoys.lab`), inverses (`dig -x 192.168.0.4`) et externes (`dig google.com`) renvoient toutes désormais un statut `NOERROR` :

![Validation résolution directe dig www.woodytoys.lab](https://github.com/user-attachments/assets/3d188b7a-a024-4c5f-b891-a82f1eef35fe)

![Validation résolution inverse](https://github.com/user-attachments/assets/2aac7fea-f7a8-4599-8f66-0cfc30c6b336)

Les postes clients peuvent désormais accéder normalement aux services internes de `woodytoys.lab` ainsi qu'à Internet.