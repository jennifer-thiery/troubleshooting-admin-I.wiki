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
