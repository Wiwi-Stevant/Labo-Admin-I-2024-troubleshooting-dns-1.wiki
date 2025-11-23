# Labo Admin I 2024 troubleshooting dns situation 1
* Auteur(s) : STEVANT William (he202476)
* Date : 23/11/25

## 1. Bug Report
Le directeur de l'entreprise Woodytoys se plaint de problèmes de connexion Internet ou d'accès aux services de l'entreprise.
### Pour reproduire ce bug nous devons utiliser la simulation GNS3 de la situation 1.
* Accéder à la simulation GNS3.
* Lancer le service DHCP avec la commande `dhcpd -d`.
* Lancer aussi le service DNS du resolveur et de SOA avec la commande `named -g` pour voir les logs.
* Ensuite faite un ping vers un nom de domaine sur internet (Ex : `ping www.google.com`)

## 2. Collecte des symptômes
### Liste des outils :
* ip a -> voir si tous les hôtes ont une ip
* Wireshark -> pour voir le chemin des paquets
* ping -> pour voir si je peux communiquer avec différents destinataires 
* dig -> permet de récupérer des infos sur un nom de domaine
* ps -A -> pour voir les processus actifs 
* nano -> pour modifier les fichiers 

Pour commencer les recherches, nous allons commencer à vérifier si les clients ont bien un ip grâce a la commande `ip a`. 
Ensuite, nous allons tester la **connectivité réseau** en lançant un capture **WireShark** et faire des pings :
* `ping 8.8.8.8` -> le ping fonctionne
* `ping www.google.com` -> le ping ne passe pas

On peut aussi essayer d'utiliser dig pour voir si on peut avoir des informations supplémentaire `dig google.com`.
<img width="847" height="1051" alt="imaaaaaaaaaaaaage" src="https://github.com/user-attachments/assets/1f15ab8c-3367-4cf8-af2f-ab77028c68c6" />

Du côté de la capture WireShark, quand on ping avec le nom de domaine (www.google.com) on voit que le client (192.168.0.12) contacte le resolveur(192.168.0.2) mais que le resolveur répond avec `Refused ... www.google.com`.
<img width="1860" height="347" alt="img" src="https://github.com/user-attachments/assets/4e24eb35-f2ab-40ba-8530-4e065476e741" />

Nous pouvons ensuit vérifier si le processus DNS est bien allumer grâce à la commande `ps -A`  
Et comme on peut le voir, il y a bien **_named -g_** dans la liste donc le problème ne peut venir que de la configuration de celui-ci.
<img width="847" height="432" alt="oooooooooooo" src="https://github.com/user-attachments/assets/3889869d-1362-4578-a5e3-de0b997aaf8b" />

## 3. Identification et description du problème
Avec touts les indices obtenus précédemment, on peut en conclure que le problème vient du service DNS. Il est bel et bien allumé, mais les requêtes DNS se soldent tousse par des échecs.
Nous allons donc regarder dans le fichier de configuration du resolveur (`named.conf`). Une fois, dedans, on voit que le `allow-recursion` est mauvais, il autorise ce qui vient du réseau `192.168.1.0` au lieu du réseau de l'entreprise qui est `192.168.0.0`.  
```conf
options {  
    directory "/var/cache/bind";  
    allow-recursion {  
        192.168.1.0/24;  
        127.0.0.1;  
    };  
};
```
<img width="771" height="367" alt="iiiiiiiiiiiiiiiiiiiiii" src="https://github.com/user-attachments/assets/ca2066cd-a00e-4a59-9fd2-4d3e5b7c952b" />

## 4. Proposition de solution
Pour résoudre le problème, il suffit juste de remplacer la ligne qui pose problème plus haut en remplacement l'ancienne adresse IP qui était `192.168.1.0` par la bonne (`192.168.0.0`).  Une fois fait, on peut redémarrer le DNS et tester pour voir si tout re fonctionne comme il faut.
<img width="897" height="857" alt="eeeeeeeeeeeeeee" src="https://github.com/user-attachments/assets/4deda1c8-ec1b-4b2f-8c5f-d6390d2adcad" />

C'est bon maintenant, on est capable de ping www.google.com et on reçoit les bonnes informations de la part de Dig.  Les employés de l'entreprise peuvent donc de nouveau utiliser pleinement internet au sein de l'entreprise.