# API
* Le site possède deux principales APIs REST qui renvoyent des données au format JSON
## addRecette
* Un POST permettant à l'utilisateur d'entrer son nom, le titre de la recette ainsi que la description en elle-même. la recette est stockée dans la base de données et est afficher en bas du site, dans la section dont le background est vert.

## getRecette
* Un GET permettant de renvoyer les recettes stockées dans la base de données et renvoyées sous format JSON. Une boucle permet de les afficher sous forme de titre - auteur - description