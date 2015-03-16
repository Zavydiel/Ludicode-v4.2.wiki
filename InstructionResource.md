# InstructionResource

## Liste des url ressources
* GET 
 * **/instructions** : Renvoie la liste des instructions
 * **/instructions/{id}** : Renvoie les informations de relative a l'instruction d'id "id"

## Table de la BDD Associée
`create table instructions (id integer primary key autoincrement, name varchar(100), code text, color integer, block integer)`
* name : Nom de l'instruction (cf balises)
* code : Code de l'instruction en javascript (cf balises)
* color : Teinte de l'instruction (entre 0 et 255)
* block : 
  * **0** : Si l'instruction est une instruction simple
  * **1** : Si l'instruction doit être suivie d'un bloque d'instruction (Ex : les conditions, les boucles...)
  * **2** : Si l'instruction est une condition avec un bloque "sinon"
* TODO : 
 * Voir pour un système de balise permettant de définir des champs éditables dans le nom de l'instruction

## Balises
* Dans le nom de l'instruction :

* Dans le code de l'instruction :
  * **%line%** Sera remplacé par le n° de la ligne (utile pour faire des variables uniques)

## Code Source
[InstructionResource.java](https://github.com/Zavydiel/Ludicode-v4.2/blob/master/src/main/java/fr/iutinfo/resources/InstructionResource.java)