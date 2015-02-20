# Serveur REST Maven Ludicode
Welcome to the Ludicode-v4.2 wiki!


## Liste des ressources.

- [User](UserResource)

GET
/users : Renvoie la liste des utilisateurs
/users/{id} : Renvoie les informations de l'utilisateur d'identifiant "id"
POST
/users : crée l'utilisateur passé en paramètre

- FriendsRelations

GET
/friends/{idUser} : Renvoie la liste des infos des utilisateurs amis à l'utilisateur d'identifiant "idUser"