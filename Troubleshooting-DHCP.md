# Troubleshooting DHCP# Troubleshooting DHCP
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

