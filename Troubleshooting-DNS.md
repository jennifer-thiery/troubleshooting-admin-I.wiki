# Troubleshooting DNS – Situation 3
* Auteur : Jennifer Thiery
* Date : 19 novembre 2026
* Usage de l'IA : L'IA a seulement été utilisée pour aider à la formulation de certaines phrases et pour la correction de fautes d'orthographe.
* Lien version initiale : [Troubleshooting DNS v1](https://github.com/jennifer-thiery/troubleshooting-admin-I/wiki/Troubleshooting-DNS/e37165661ee46a22920188e2f8e2c895d4fa41dd)


## 1. Bug Report
Retour utilisateurs : Les utilisateurs (directeur et employés) n'arrivent pas à accéder aux services internes de l'entreprise, notamment le site web et les mails.

Le bug est reproductible en utilisant le logiciel GNS3. Pour le voir, il faut :
1. Démarrer tous les appareils présents dans l'infrastructure
2. Sur le serveur DHCP, lancer la commande `dhcpd -d`
3. Sur le résolveur DNS, lancer la commande `named -g`
4. Sur le SOA, lancer la commande `named -g`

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

#### Résolution DNS interne
La résolution DNS vers l'extérieur fonctionne bien, mais quand on veut établir une connexion avec un service interne, la connexion ne se fait pas. Testons avec un `ping www.woodytoys.lab` : 

→ Résultat attendu : Le nom est résolu en `192.168.0.4`.

→ Résultat obtenu : La résolution de nom échoue.

```
root@direction:/# ping www.woodytoys.lab
ping: www.woodytoys.lab: Name or service not known
```

En consultant les logs du résolveur, on voit `network unreachable resolving`. 

```
16-Dec-2026 13:15:03.398 network unreachable resolving './NS/IN': 2001:7fd::1#53
16-Dec-2026 13:15:03.401 network unreachable resolving './NS/IN': 2001:500:12::d0d#53
16-Dec-2026 13:15:03.401 network unreachable resolving './NS/IN': 2001:500:2d::d#53
16-Dec-2026 13:15:03.401 network unreachable resolving './NS/IN': 2001:500:2::c#53
16-Dec-2026 13:15:03.401 network unreachable resolving './NS/IN': 2001:500:9f::42#53
16-Dec-2026 13:15:03.401 network unreachable resolving './NS/IN': 2001:503:ba3e::2:30#53
16-Dec-2026 13:15:04.199 network unreachable resolving 'woodytoys.lab/NS/IN': 2001:500:2f::f#53
16-Dec-2026 13:15:04.202 network unreachable resolving './NS/IN': 2001:500:2f::f#53
16-Dec-2026 13:15:04.593 shut down hung fetch while resolving 'www.woodytoys.lab.woodytoys.lab/A'
16-Dec-2026 13:15:04.593 shut down hung fetch while resolving 'www.woodytoys.lab.woodytoys.lab/AAAA'
16-Dec-2026 13:15:05.003 network unreachable resolving './NS/IN': 2001:7fe::53#53
16-Dec-2026 13:15:06.606 network unreachable resolving './NS/IN': 2001:500:a8::e#53
16-Dec-2026 13:15:11.412 network unreachable resolving './NS/IN': 2001:dc3::35#53
16-Dec-2026 13:15:12.213 network unreachable resolving './NS/IN': 2001:500:1::53#53
16-Dec-2026 13:15:12.593 resolver priming query complete: timed out
```

**Conclusion** : Seule la résolution des noms de domaines internes échoue. 

#### Analyse Wireshark
En regardant la capture wireshark durant le ping, on voit que le client fait une requête pour `www.woodytoys.lab` au resolveur, mais qu'il lui répond avec `No such name` avec le SOA de la racine. Ici, le résolveur va aller demander au Root Server quels NS gèrent le TLD `.lab`. Mais comme `.lab` est un domaine privé, il est incapable de donné une réponse.

![Wireshark ping www.woodytoys.lab](images/wireshark-troubleshooting-dns.png)

#### Services à l'écoute sur le SOA
On vérifie que le service DNS (`named`) écoute sur le port 53 avec `netstat -ntlup`. On voit que le service DNS est démarré et le port 53 est ouvert.
```
root@soa:/# netstat -ntlup
Active Internet connections (only servers)
Proto Recv-Q Send-Q Local Address           Foreign Address         State       PID/Program name    
tcp        0      0 127.0.0.1:53            0.0.0.0:*               LISTEN      594/named           
tcp        0      0 127.0.0.1:53            0.0.0.0:*               LISTEN      594/named           
tcp        0      0 127.0.0.1:953           0.0.0.0:*               LISTEN      594/named           
tcp        0      0 127.0.0.1:953           0.0.0.0:*               LISTEN      594/named           
tcp        0      0 192.168.0.3:53          0.0.0.0:*               LISTEN      594/named           
tcp        0      0 192.168.0.3:53          0.0.0.0:*               LISTEN      594/named           
tcp6       0      0 ::1:953                 :::*                    LISTEN      594/named           
tcp6       0      0 ::1:953                 :::*                    LISTEN      594/named           
udp        0      0 192.168.0.3:53          0.0.0.0:*                           594/named           
udp        0      0 192.168.0.3:53          0.0.0.0:*                           594/named           
udp        0      0 127.0.0.1:53            0.0.0.0:*                           594/named           
udp        0      0 127.0.0.1:53            0.0.0.0:*                           594/named
```

#### Demande directe au SOA sans passer par le résolveur
Pour voir si c'est le SOA le problème, on interroge depuis le poste de la direction si le SOA connaît le nom/adresse de `www.woodytoys.lab` avec `dig @192.168.0.3 www.woodytoys.lab`.

→ Résultat attendu : Le SOA répond avec `192.168.0.4`.

→ Résultat obtenu : Le SOA répond avec `192.168.0.4`.

```
root@direction:/# dig @192.168.0.3 www.woodytoys.lab
;; communications error to 192.168.0.3#53: timed out

; <<>> DiG 9.18.28-0ubuntu0.20.04.1-Ubuntu <<>> @192.168.0.3 www.woodytoys.lab
; (1 server found)
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 36569
;; flags: qr aa rd; QUERY: 1, ANSWER: 1, AUTHORITY: 0, ADDITIONAL: 1
;; WARNING: recursion requested but not available

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 1232
; COOKIE: fd8a03c21707c368010000006b01c1a1833f7354024e5264 (good)
;; QUESTION SECTION:
;www.woodytoys.lab.		IN	A

;; ANSWER SECTION:
www.woodytoys.lab.	86400	IN	A	192.168.0.4

;; Query time: 4 msec
;; SERVER: 192.168.0.3#53(192.168.0.3) (UDP)
;; WHEN: Thu Nov 19 18:06:57 UTC 2026
;; MSG SIZE  rcvd: 90
```

**Conclusion** : Le SOA répond correctement au requête.

## 3. Identification et description du problème
Pour résumer :
* Les postes n'arrivent pas à accéder aux services internes du domaine `woodytoys.lab`.
* La connexion vers internet par adresse ip ou par nom de domaine fonctionne parfaitement avec `ping 8.8.8.8` ou `ping www.google.com`. 
* La trace Wireshark montre que le poste interroge le résolveur, mais qu'il lui répond avec `No such name` après avoir intérrogé le Root Server.
* Le SOA n'est pas le problème. Lors d'un `dig @192.168.0.3 www.woodytoys.lab`, l'adresse du serveur web est donnée.
* Hypothèse : Le transfert des requêtes DNS pour la zone interne `woodytoys.lab` est mal configuré dans le resolveur.


En consultant le fichier de configuration `/etc/bind/named.conf` dans le résolveur, on trouve ceci :

```
options {
        directory "/var/cache/bind";
        allow-recursion {
                        192.168.0.0/24;
                        127.0.0.1/32;
        };
        // Configure the IPs to listen on here.
        listen-on { any; };
        listen-on-v6 { none; };
        pid-file "/var/run/named/named.pid";
        allow-transfer { none; };
        dnssec-validation no;
};

zone "." IN {
    type hint;
    file "/usr/share/dns/root.hints";
};
```

On voit que seule la zone racine a été configurée et aucune zone pour `woodytoys.lab`. 


## 4. Proposition de solution
Le problème peut être résolu en ajoutant une zone de type forward pour rediriger les requêtes DNS vers le SOA interne.
```
zone "woodytoys.lab" IN {  
    type forward;  
    forwarders { 192.168.0.3; };  # ip du serveur SOA
	forward only;  
};
```

Pour vérifier que le bug est corrigé, il suffit de refaire un `ping www.woodytoys.lab` sur le poste de la direction :

```
root@direction:/# ping www.woodytoys.lab
PING www.woodytoys.lab (192.168.0.4) 56(84) bytes of data.
64 bytes from 192.168.0.4 (192.168.0.4): icmp_seq=1 ttl=64 time=1.30 ms
64 bytes from 192.168.0.4 (192.168.0.4): icmp_seq=2 ttl=64 time=0.365 ms
64 bytes from 192.168.0.4 (192.168.0.4): icmp_seq=3 ttl=64 time=0.431 ms
^C
--- www.woodytoys.lab ping statistics ---
3 packets transmitted, 3 received, 0% packet loss, time 2044ms
rtt min/avg/max/mdev = 0.365/0.698/1.299/0.425 ms
```

