# Troubleshooting DNS – Situation 3
* Auteur : Jennifer Thiery
* Date : 19 novembre 2026
* Usage de l'IA : L'IA a seulement été utilisée pour aider à la formulation de certaines phrases et pour la correction de fautes d'orthographe.


## 1. Bug Report
Retour utilisateurs : Les utilisateurs (directeur et employés) n'arrivent pas à accéder aux services internes de l'entreprise, notamment le site web et les mails.

Le bug est reproductible en utilisant le logiciel GNS3. Pour le voir, il faut :
1. Démarrer tous les appareils présents dans l'infrastructure
2. Sur le serveur DHCP, lancer la commande `dhcpd -d`
3. Sur le résolveur DNS, lancer la commande `named -g`

Ci-dessous, le schéma de l'infrastructure analysée. Pour reproduire le bug, il faut simuler depuis un poste, une connexion vers un des services de l'entreprise avec `ping www.woodytoys.lab` ou `ping mail.woodytoys.lab`. Et cette connexion échoue.

![Infrastructure Troubleshooting DNS](images/infrastructure-troubleshooting-dns.png)


## 2. Collecte des symptômes
### Connectivité réseau
Pour vérifier la connectivité à internet, on effectue un ping du poste de la direction vers un hôte distant : `ping 8.8.8.8`.

→ Résultat attendu : Le poste reçoit une réponse ICMP Echo Reply.

→ Résultat obtenu : L'hôte distant à bien répondu au ping.

```
root@direction:/# ping 8.8.8.8
PING 8.8.8.8 (8.8.8.8) 56(84) bytes of data.
64 bytes from 8.8.8.8: icmp_seq=1 ttl=127 time=22.8 ms
64 bytes from 8.8.8.8: icmp_seq=2 ttl=127 time=18.7 ms
64 bytes from 8.8.8.8: icmp_seq=3 ttl=127 time=18.4 ms
^C
--- 8.8.8.8 ping statistics ---
3 packets transmitted, 3 received, 0% packet loss, time 2004ms
rtt min/avg/max/mdev = 18.439/19.977/22.804/2.001 ms
```
**Conclusion** : Les postes disposent bien d'une connectivité vers Internet. 


### Connectivité applicative
#### Résolution DNS externe
Pour vérifier la connectivité à internet via un nom de domaine (résolution DNS), on effectue un ping du poste de la direction vers un hôte distant : `ping www.google.com`.

→ Résultat attendu : Le nom est résolu et le poste reçoit une réponse ICMP Echo Reply.

→ Résultat obtenu : L'hôte distant à bien répondu au ping.

```
root@direction:/# ping www.google.com
PING www.google.com (142.251.156.119) 56(84) bytes of data.
64 bytes from 142.251.156.119 (142.251.156.119): icmp_seq=1 ttl=127 time=20.4 ms
64 bytes from 142.251.156.119 (142.251.156.119): icmp_seq=2 ttl=127 time=22.7 ms
64 bytes from 142.251.156.119 (142.251.156.119): icmp_seq=3 ttl=127 time=21.0 ms
^C
--- www.google.com ping statistics ---
3 packets transmitted, 3 received, 0% packet loss, time 2002ms
rtt min/avg/max/mdev = 20.382/21.358/22.692/0.976 ms
```
**Conclusion** : Le serveur DHCP a bien été configuré avec l'adresse ip du résolveur et le résolveur fonctionne. Il sait résoudre les noms de domaines publics. 
