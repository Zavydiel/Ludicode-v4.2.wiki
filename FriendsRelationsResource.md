# FriendsRelationsResource

## Liste des URL Ressource
* GET
 * **/friends/{idUser}** : Renvoie la liste des infos des utilisateurs amis à l'utilisateur d'identifiant "idUser"

## Table de la BDD Associée
`create table friendsRelations (idUser integer, idFriend integer);`