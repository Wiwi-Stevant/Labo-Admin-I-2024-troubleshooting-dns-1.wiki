# Labo Admin I 2024 troubleshooting dns situation 1
* Auteur(s) : STEVANT William (he202476)
* Date : 23/11/25

## 1. Bug Report
* le directeur de l'entreprise Woodytoys se plaint de problèmes de connexion Internet ou d'accès aux services de l'entreprise.
### Pour repeoduir ce bug nous devons utiliser la simulation GNS3 de la situation 1.
* Accer à la simulation GNS3.
* Lancer le service DHCP avec la commande `dhcpd -d`.
* Lancer aussi le service DNS du resolveur et de SOA avec la commande `named -g` pour voir les logs.
* Ensuite faite un ping vers un nom de domaine sur internet (Ex : `ping www.google.com`)

## 2. Collecte des symptômes

### Liste des outils :
* Wireshark -> pour voir le chemain des packets
* ps -A -> pour voir les processus actifs 
* ping -> pour voir si je peux communiquer avec différents destinataires 
* ip a -> voir si tous les hotes ont une ip
* nano -> pour modifier les fichiers 
* dig -> permet de récupérer des infos sur un nom de domain

## 3. Identification et description du problème

## 4. Proposition de solution
