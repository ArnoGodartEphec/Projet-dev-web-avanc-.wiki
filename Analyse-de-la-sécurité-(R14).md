# Analyse de la sécurité 
## Sécurité serveur
* Le site est hébergé grâce au sous-domaine arno-godart.wecodx.com de la mini-entreprise [Wecodx](https://www.wecodx.com/). Le serveur web est fourni par le site [https://www.lws.fr/](https://www.lws.fr/) Cela permet une sécurité accrue.

## Sécurité base de données
* [ https://www.lws.fr/ ]( https://www.lws.fr/) fournit également un solution de base de données en ligne (type MariaDB) qui est gérable via un portail PHPMyAdmin, protégé évidement par un mot de passe.
## Sécurité générale
La sécurité est un point fondamental lors du développement d'un site web. En effet, pour assurer le bon fonctionnement du site il faut analyser les risques et identifier les plus importants : 
* Garder tous ses logiciels à jour. Par exemple, j'utilise (à l'heure ou j'écris cette phrase) la dernière version de PHP stable et disponible (7.4.1).
* Sécuriser sa base de données en changeant bien évidemment les mots de passes et noms d'utilisateur.
* Les données transmises par les APIs ne sont pas forcément protégées car elles ne comportent que des informations publiques (Titre d'une recette, la recette en elle même et le pseudo de l'utilisateur si il ne met pas son vrai nom).
* Quand on créé un compte, le mot de passe doit être haché via la fonction password_hash, ce qui permet de chiffrer le mot de passe. Quand on se connecte, une fonction isPasswordCorrect() va vérifier le hash du mot de passe et le mot de passe entré.