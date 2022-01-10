# Super Fridge Manager


## Introduction

Pour notre projet de développement web de 3 année en Bachelor Développement logiciel et multimédia, l'objectif est de créer une application qui permettra de savoir ce qu'il y a dans un réfrigérateur. Il y aura la liste des produits et leurs dates de péremption.

## Objectif

### Primaire:

- Ajouter un article dans le frigo
- Pouvoir scanner (code-barres) les articles que l'on met dans le frigo avec la caméra du téléphone pour avoir le nom ainsi qu'une date estimée du temps avant péremption
- Pouvoir rentrer à la main les noms/ date etc...(pour les articles qu'on ne peut pas scanner).
- Bouton de sélection rapide de produit type petit pain / fruit / légume /..., comme sur les caisses self de la Coop avec des catégories
- Pouvoir déstocker un produit du frigo à son utilisation
- Avoir des alertes quand notre produit arrive à péremption
    - soit on rentre la date à la main
    - soit on utilise une base de données qui estime la durée de vie du produit
        - avec bouton supplémentaire "produit acheté qui périme bientôt" qui réduit la durée de vie du produit
- Visualisation en temps réel des articles, leur date estimée ou non de péremption, photo, catégorie, date d'ajout


### Secondaire:

- Pour les produits qu'on veut toujours avoir, générer automatiquement la liste des courses quand il y en a plus tout
- Proposition de recettes en fonction du contenu du frigo
    - Utiliser une API externe?
    - Édition possible des recettes via la version PC
    - Sélection de recettes végan, végétariennes, ...
- Si on dit "je fais la recette", déstocker automatiquement les ingrédients
- Évaluation (graphes) de la qualité de la nourriture dans le frigo avec le nutri-score
- Statistique d'utilisation de certains produits (qu'est-ce qu'on consomme le plus, quand est-ce qu'il est prévu qu'un produit nous manque en fonction de ça)
- Visualisation en temps réel des catégories et de leur taux de remplissage


## Exemple d'utilisation

L'application permettra de diminuer le gaspillage alimentaire. On pourra scanner le code-barres d'un article et obtenir une estimation du temps de péremption. Ce qui permettra d'avoir une vue globale des aliments présents dans le réfrigérateur.

Professeur responsable du Projet: Grunenwald David