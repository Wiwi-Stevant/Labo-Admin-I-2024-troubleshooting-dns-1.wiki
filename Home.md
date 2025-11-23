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

Pour commencer les recherches, nous allons commencer a vérifier si les clients ont bien un ip grace a la commande `ip a`. 
Ensuite nous allons tester la **connectivité réseau** en lancant un capture **WireShark** et faire des pings :
* `ping 8.8.8.8` -> le ping fonctionne
* `ping www.google.com` -> le ping ne passe pas

On peut aussi essayer d'utiliser dig pour voir si on peut avoir des informations supplémentaire `dig google.com`.
<img width="847" height="1051" alt="imaaaaaaaaaaaaage" src="https://github.com/user-attachments/assets/1f15ab8c-3367-4cf8-af2f-ab77028c68c6" />

Du côté de la capture WireShark, quand on ping avec le nom de domaine (www.google.com) on voit que le client(192.168.0.12) contacte le resolveur(192.168.0.2) mais que le resolveur répond avec `Refused ... www.google.com`.
<img width="1860" height="647" alt="img" src="https://github.com/user-attachments/assets/4e24eb35-f2ab-40ba-8530-4e065476e741" />

## 3. Identification et description du problème
Avec tout les indices obtenu précédemment on peut en conclure que le problème vient du service DNS. Il est belle et bien allumer mais les requêtes DNS se solde touse par des écheques.
Nous allons donc regardé dans le fichier de configuration du resolveur (`named.conf`). Une fois dedans on voit que le `allow-recursion` est mauvais, il autorise ce qui vient du réseau `192.168.1.0` au lieux du réseau de l'entreprise qui est `192.168.0.0`.  
```conf
options {  
    directory "/var/cache/bind";  
    allow-recursion {  
        192.168.1.0/24;  
        127.0.0.1;  
    };  
};
```

## 4. Proposition de solution
