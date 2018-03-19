# Les bases de données

Les bases de données comprennent un lot non négligeable de théorie:
1. Pour créer une collection, il faut créer un fichier .js dans le dossier ./imports/api.
2. Ce fichier .js doit au moins contenir le code suivant: **import { Mongo } from 'meteor/mongo';** et **export const MaCollec = new Mongo.Collection('maCollec');**. Attention à la convention d'écriture: la constante prend _toujours_ une majuscule! Cela permet de la différencier d'une variable lorsque qu'on la réfère dans le code.
3. Pour référencer la BD dans le JS, justement, on utilise MaCollec._méthode_.
4. Il y a différentes méthodes, mais on va parler ici des trois principales:
     * .find({}): qui permet de chercher dans la BD (prend une **query** et optionnellement une **projection**)
     * .update({}): qui permet de mettre à jour la BD (on utilise une **query** suivie de l'**update** et des **options**)
     * .remove({}): qui permet de supprimer un élément de la BD (on utilise une **query** et c'est tout)

Pour plus d'infos, consultez la documentation:
* [Mise en place de la BD (Meteor)](https://www.meteor.com/tutorials/blaze/collections)
* [Les collections (Docu API)](https://docs.meteor.com/api/collections.html)
* [Apprendre Meteor](https://mquandalle.gitbooks.io/apprendre-meteor/content/017-collections.html)
* [.find( { query, projection } )](https://docs.mongodb.com/manual/reference/method/db.collection.find/)
* [.update( { query, update, option } )](https://docs.mongodb.com/manual/reference/method/db.collection.update/)
* [.remove( { query } )](https://docs.mongodb.com/manual/reference/method/db.collection.remove/)