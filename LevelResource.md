# LevelResource

## Liste des URL Ressource
* GET
 * **/levels** : Renvoie la liste des niveaux enregistrés dans la base de donnée
 * **/levels/{id}** : Renvoie le niveau d'identifiant "{id}"


## Table de la BDD Associée
`create table levels (id integer primary key autoincrement, name varchar(100), content text, author text);`


## Source code
[LevelResource.java](https://github.com/Zavydiel/Ludicode-v4.2/blob/master/src/main/java/fr/iutinfo/resources/LevelResource.java)