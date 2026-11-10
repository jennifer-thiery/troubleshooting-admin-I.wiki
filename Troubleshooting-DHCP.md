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

