# LevelResource

## Liste des URL Ressource
* GET
 * **/levels** : Renvoie la liste des niveaux enregistrés dans la base de donnée
 * **/levels/{id}** : Renvoie le niveau d'identifiant "{id}"


## Table de la BDD Associée
`create table levels (id integer primary key autoincrement, name varchar(100), content text, instructions text, max_instructions integer, author text);`
* content : Tableau à deux dimensions représentant la grille du niveau (cf plus bas)
* instructions : Tableau avec les identifiants des instructions autorisées pour résoudre le niveau
* max_instructions : Nombre maximum d'instructions pour résoudre le niveau
* Idées : 
  * Clé étrangère sur users(id) pour author ? Permet de voir le profil du créateur (+ ces autres créations) mais oblige a être inscrit pour créer des niveaux.
  * Champs description du niveau ?
  * Champs solution (code js pour résoudre le niveau) ?


## Format de la grille
* Tableau a deux dimensions d'entiers : 
  * **0** : Case vide (#EEEEEE)
  * **1** : Mur (#222222)
  * **2** : Départ (#FF0000)
  * **3** : Arrivée (#FFFF00)


## Source code
[LevelResource.java](https://github.com/Zavydiel/Ludicode-v4.2/blob/master/src/main/java/fr/iutinfo/resources/LevelResource.java)