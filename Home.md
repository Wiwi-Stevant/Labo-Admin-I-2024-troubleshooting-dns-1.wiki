# Labo Admin I 2024 troubleshooting dns situation 1
* Auteur(s) : STEVANT William (he202476)
* Date : 23/11/25

## 1. Bug Report
Le directeur de l'entreprise Woodytoys se plaint de problèmes de connexion Internet ou d'accès aux services de l'entreprise.
### Pour repeoduir ce bug nous devons utiliser la simulation GNS3 de la situation 1.
* Accer à la simulation GNS3.
* Lancer le service DHCP avec la commande `dhcpd -d`.
* Lancer aussi le service DNS du resolveur et de SOA avec la commande `named -g` pour voir les logs.
* Ensuite faite un ping vers un nom de domaine sur internet (Ex : `ping www.google.com`)

## 2. Collecte des symptômes
### Liste des outils :
* ip a -> voir si tous les hotes ont une ip
* Wireshark -> pour voir le chemain des packets
* ping -> pour voir si je peux communiquer avec différents destinataires 
* dig -> permet de récupérer des infos sur un nom de domain
* ps -A -> pour voir les processus actifs 
* nano -> pour modifier les fichiers 

Pour commencer les recherches, nous allons commencer a vérifier si les clients ont bien un ip grace a la commande `ip a`. Ensuite nous allons tester la **connectivité réseau** en effectuant des pings :
* `ping 8.8.8.8` -> ok
* `ping www.google.com` -> pas ok



## 3. Identification et description du problème

## 4. Proposition de solution
