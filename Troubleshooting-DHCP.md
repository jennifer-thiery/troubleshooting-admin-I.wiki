# Troubleshooting DHCP
* Auteur : Jennifer Thiery
* Date : 10 novembre 2026
## 1. Bug Report
Retour utilisateurs : Un seul poste peut se connecter à Internet à la fois, de façon instable. Quand un poste perd la connexion, un autre la retrouve.

Le bug est reproductible en utilisant le logiciel GNS3. Pour voir le bug, il faut :
1. Allumer tous les appareils présents dans l'infrastructure (2 serveurs et 2 postes)
2. Sur le serveur DHCP, lancer la commande `dhcpd -d`
3. Sur le résolveur DNS, la commande `named -g`

Ci-dessous, le schéma de l'infrastructure que nous allons analysée. Pour reproduire le bug, il faut `ping 8.8.8.8` sur les deux postes en mêmes temps. On peut bien voir que le ping ce fait, mais sur un poste à la fois.

![Infrastructure Troubleshooting DHCP](images/infrastructure-troubleshooting-dhcp.png)

## 2. Collecte des symptômes
### Connectivité réseau
Pour vérifier la connectivité à internet, on effectue un ping vers un hôte distant sur les 2 postes en même temps.

→ Résultat attendu : Chaque poste reçoit une réponse ICMP Echo Reply, avec icmp_seq qui se suivent et aucune perte.

→ Résultat obtenu : Ces réponses se dispersent entre les 2 postes et donc une grande perte chez les 2 hôtes.

```
root@direction:/# ping 8.8.8.8
PING 8.8.8.8 (8.8.8.8) 56(84) bytes of data.
64 bytes from 8.8.8.8: icmp_seq=1 ttl=127 time=22.8 ms
64 bytes from 8.8.8.8: icmp_seq=3 ttl=127 time=19.0 ms
64 bytes from 8.8.8.8: icmp_seq=4 ttl=127 time=22.0 ms
64 bytes from 8.8.8.8: icmp_seq=5 ttl=127 time=18.2 ms
64 bytes from 8.8.8.8: icmp_seq=6 ttl=127 time=18.2 ms
^C
--- 8.8.8.8 ping statistics ---
11 packets transmitted, 5 received, 54.5455% packet loss, time 10199ms
rtt min/avg/max/mdev = 18.217/20.040/22.769/1.952 ms
```
```
root@atelier:/# ping 8.8.8.8
PING 8.8.8.8 (8.8.8.8) 56(84) bytes of data.
64 bytes from 8.8.8.8: icmp_seq=6 ttl=127 time=20.2 ms
64 bytes from 8.8.8.8: icmp_seq=7 ttl=127 time=19.1 ms
64 bytes from 8.8.8.8: icmp_seq=8 ttl=127 time=19.6 ms
64 bytes from 8.8.8.8: icmp_seq=9 ttl=127 time=20.3 ms
64 bytes from 8.8.8.8: icmp_seq=10 ttl=127 time=21.7 ms
64 bytes from 8.8.8.8: icmp_seq=11 ttl=127 time=23.3 ms
^C
--- 8.8.8.8 ping statistics ---
11 packets transmitted, 6 received, 45.4545% packet loss, time 10150ms
rtt min/avg/max/mdev = 19.093/20.692/23.292/1.411 ms
```

<br>

Pour vérifier que les adresses ip on correctement été attribuées, on affiche leur adresse ip avec `ip a`

→ Résultat attendu : Les 2 postes ont une adresse ip différente.

→ Résultat obtenu : Les 2 postes ont la même adresse ip.

```
root@direction:/# ip a
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host 
       valid_lft forever preferred_lft forever
7: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UNKNOWN group default qlen 1000
    link/ether 52:82:56:59:5d:f9 brd ff:ff:ff:ff:ff:ff
    inet 192.168.0.10/24 scope global eth0
       valid_lft forever preferred_lft forever
```
```
root@atelier:/# ip a
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host 
       valid_lft forever preferred_lft forever
8: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UNKNOWN group default qlen 1000
    link/ether ce:e5:0e:df:0e:03 brd ff:ff:ff:ff:ff:ff
    inet 192.168.0.10/24 scope global eth0
       valid_lft forever preferred_lft forever
```

**Conclusion** : Les postes disposent d'une bonne connexion à internet. Mais puisque les 2 postes on une-même adresse ip, la connexion s'alterne entre les 2 postes quand une connexion vers internet ce fait en même temps.

### Couche Transport
Avec Wireshark nous allons vérifier si une connexion DHCP (DORA) se fait bien entre un poste (direction) et le serveur DHCP. Après avoir démarrer un client dhcp sur un des postes, on voit sur notre capture qu'un échange DORA complet a bien eu lieu. La communication transport fonctionne donc correctement.

![Wireshark Connexion DHCP](images/wireshark-troubleshooting-dhcp.png)

Mais quand on veut démarrer un client sur l'autre poste (atelier), seulement un Discover se fait. 

```
root@atelier:/# dhclient -r
root@atelier:/# dhclient -v
Internet Systems Consortium DHCP Client 4.4.1
Copyright 2004-2018 Internet Systems Consortium.
All rights reserved.
For info, please visit https://www.isc.org/software/dhcp/

Listening on LPF/eth0/82:7d:26:1d:03:bc
Sending on   LPF/eth0/82:7d:26:1d:03:bc
Sending on   Socket/fallback
DHCPDISCOVER on eth0 to 255.255.255.255 port 67 interval 3 (xid=0xb4fb604b)
DHCPDISCOVER on eth0 to 255.255.255.255 port 67 interval 6 (xid=0xb4fb604b)
```

En regardant les logs dans le serveur DHCP, on voit que lors de la connexion du deuxième client un `no free leases` s'affiche. Ce qui veut dire que il n'y a plus d'ip disponible pour le deuxième client.

```
root@dhcp:/etc/dhcp# dhcpd -d
Internet Systems Consortium DHCP Server 4.4.1
Copyright 2004-2018 Internet Systems Consortium.
All rights reserved.
For info, please visit https://www.isc.org/software/dhcp/
Config file: /etc/dhcp/dhcpd.conf
Database file: /var/lib/dhcp/dhcpd.leases
PID file: /var/run/dhcpd.pid
Wrote 1 leases to leases file.
Listening on LPF/eth0/76:f7:9a:32:a4:15/192.168.0.0/24
Sending on   LPF/eth0/76:f7:9a:32:a4:15/192.168.0.0/24
Sending on   Socket/fallback/fallback-net
Server starting service.
DHCPRELEASE of 192.168.0.10 from 52:82:56:59:5d:f9 via eth0 (found)
DHCPDISCOVER from 52:82:56:59:5d:f9 via eth0
DHCPOFFER on 192.168.0.10 to 52:82:56:59:5d:f9 (direction) via eth0
DHCPDISCOVER from 52:82:56:59:5d:f9 (direction) via eth0
DHCPOFFER on 192.168.0.10 to 52:82:56:59:5d:f9 (direction) via eth0
DHCPREQUEST for 192.168.0.10 (192.168.0.1) from 52:82:56:59:5d:f9 (direction) via eth0
DHCPACK on 192.168.0.10 to 52:82:56:59:5d:f9 (direction) via eth0
DHCPREQUEST for 192.168.0.10 from 82:7d:26:1d:03:bc via eth0: lease 192.168.0.10 unavailable.
DHCPNAK on 192.168.0.10 to 82:7d:26:1d:03:bc via eth0
DHCPDISCOVER from 82:7d:26:1d:03:bc via eth0: network 192.168.0.0/24: no free leases
DHCPDISCOVER from 82:7d:26:1d:03:bc via eth0: network 192.168.0.0/24: no free leases
```

**Conclusion** : Il n'y a aucun problème dans la communication transport lors d'une première connexion vers le serveur DHCP. Mais le problème vient du faite que le serveur DHCP est dans l'incapabilité de fournir une deuxième adresse ip pour l'autre client.


## 3. Identification et description du problème
Pour résumé :
* La connexion internet se fait sur un seul poste à la fois.
* On investiguant, on voit que un ping 8.8.8.8 sur les deux postes en même temps n'est pas possible sans avoir de pertes chez les deux pings. Cela est due au faite que les deux postes présent dans l'infrastructure on la même adresse ip.
* Après avoir démarrer un nouveau client DHCP chez les deux postes, on voit que l'attribution d'une adresse ip fonctionne très bien au premier poste, mais une deuxième attribution ne se passe pas comme prevue. Le serveur DHCP n'a plus d'adresse ip disponible pour donner au deuxième poste.
* Hypothèse : La plage d'adresses ip disponible a mal été configurée dans le serveur DHCP.

En consultant le fichier de configuration `/etc/dhcp/dhcpd.conf`, on trouve ceci :

```
authoritative;
default-lease-time 12;
max-lease-time 12;
subnet 192.168.0.0 netmask 255.255.255.0 {
        option routers 192.168.0.254;
        option subnet-mask 255.255.255.0;
        range 192.168.0.10 192.168.0.10;    # une seule adresse disponible
        option domain-name "woodytoys.lab";
        option domain-name-servers 192.168.0.2;
}
```
On voit bien qu'il y a une erreur dans la configuration du `range`. Une seule adresse pourra être attribuée par le serveur dhcp.


## 4. Proposition de solution
Le problème peut être resolu en remplaçant la plage d'adresse (ex. `range 192.168.0.10 192.168.0.20`) et en redémarrant le serveur.

Pour vérifier que le bug est bien corrigé, il suffit de refaire un `ping 8.8.8.8` sur les deux postes en même temps :

```
root@direction:/# ping 8.8.8.8
PING 8.8.8.8 (8.8.8.8) 56(84) bytes of data.
64 bytes from 8.8.8.8: icmp_seq=1 ttl=127 time=24.2 ms
64 bytes from 8.8.8.8: icmp_seq=2 ttl=127 time=29.8 ms
64 bytes from 8.8.8.8: icmp_seq=3 ttl=127 time=22.4 ms
64 bytes from 8.8.8.8: icmp_seq=4 ttl=127 time=18.1 ms
64 bytes from 8.8.8.8: icmp_seq=5 ttl=127 time=18.2 ms
64 bytes from 8.8.8.8: icmp_seq=6 ttl=127 time=21.3 ms
^C
--- 8.8.8.8 ping statistics ---
6 packets transmitted, 6 received, 0% packet loss, time 5007ms
rtt min/avg/max/mdev = 18.087/22.331/29.785/3.977 ms
```

```
root@atelier:/# ping 8.8.8.8
PING 8.8.8.8 (8.8.8.8) 56(84) bytes of data.
64 bytes from 8.8.8.8: icmp_seq=1 ttl=127 time=23.7 ms
64 bytes from 8.8.8.8: icmp_seq=2 ttl=127 time=20.4 ms
64 bytes from 8.8.8.8: icmp_seq=3 ttl=127 time=21.0 ms
64 bytes from 8.8.8.8: icmp_seq=4 ttl=127 time=18.5 ms
64 bytes from 8.8.8.8: icmp_seq=5 ttl=127 time=20.2 ms
^C
--- 8.8.8.8 ping statistics ---
5 packets transmitted, 5 received, 0% packet loss, time 4004ms
rtt min/avg/max/mdev = 18.463/20.744/23.687/1.698 ms
```

On peut également vérifier que les deux postes on bien deux adresses ip différentes :

```
root@direction:/# ip a
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host 
       valid_lft forever preferred_lft forever
7: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UNKNOWN group default qlen 1000
    link/ether 52:82:56:59:5d:f9 brd ff:ff:ff:ff:ff:ff
    inet 192.168.0.13/24 brd 192.168.0.255 scope global dynamic eth0
       valid_lft 5sec preferred_lft 5sec
```

```
root@atelier:/# ip a
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host 
       valid_lft forever preferred_lft forever
11: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UNKNOWN group default qlen 1000
    link/ether 82:7d:26:1d:03:bc brd ff:ff:ff:ff:ff:ff
    inet 192.168.0.12/24 brd 192.168.0.255 scope global dynamic eth0
       valid_lft 7sec preferred_lft 7sec

```