# Site
Le site est composé d'une page classique, découpé en 3 "parties" : 
* La 1e : un header avec une photo et le titre
* la 2e : Les 2 formulaires, un permettant de se connecter (et de se déconnecter le cas échéant)
* la 3e : la partie où les recettes apparaissent

Le site possède une architecture assez classique, la page est hébergée sur un serveur web Apache ainsi qu'une DB en MariaDB. 2 APIs font les liens avec la DB ainsi qu'un PDO de connexion.