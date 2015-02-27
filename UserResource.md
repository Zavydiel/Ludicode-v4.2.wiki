# UserResource

## Liste des url ressources
* GET 
 * **/users** : Renvoie la liste des utilisateurs 
 * **/users/{id}** : Renvoie les informations de l'utilisateur d'identifiant "id" POST /users : crée l'utilisateur passé en paramètre

* POST
 * **/users/register** : Enregistre l'utilisateur passé en paramètre de la requête POST 
 * **/users/login** : Log l'utilisateur passé en paramètre (vérifie mdp/pseudo)

## Table de la BDD Associée
`create table users (id integer primary key autoincrement, name varchar(100))`

## Code Source
[UserResource.java](https://github.com/Zavydiel/Ludicode-v4.2/blob/master/src/main/java/fr/iutinfo/resources/UserResource.java)