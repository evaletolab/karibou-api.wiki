# La connaissance crée la qualité 
L'objet de ce document est de pouvoir déterminer l'étendu des entités et relations que l'on peut trouver à partir des données à disposition dans karibou. Ces entités et relations doivent nous aider à améliorer la qualité du projet par inférence d'informations supplémentaires. 

## Pourquoi ne pas directement implémenter les fonctions de statistique comme un service?
Le service, la fonction de statistique est une manière rapide et efficace de questionner la base de données. Le problème de cette méthode c'est son manque de liberté. A part faire son travail aucune information supplémentaire n'est disponible.

## La solution avec le graph de donnée, 
Pour l'instant chaque objet de la base (commande, utilisateur, produit, boutique, etc.) à une réalité figée, comme une photo. Il est nécessaire de faire émerger un mouvement, une dynamique entre toutes ces entités sans pour autant prédéterminer les scénarios possibles. C'est l''idée principale du couplage dynamique avec un graph de relation.

Le scope des données concerne:
* le contenu d'un produit et son activité dans le temps
* le contenu d'une boutique et son activité dans le temps
* l'activité des utilisateurs 
 * login, likes, commandes, produits vues|commandés, etc, commentaires, ... 

## quelques use case de réflexion pour nous aider à dessiner un premier modèle du graph
On utilisera ici un pseudo NLP traduit en SPARQL  
* la liste des produits commandés d'un utilisateurs
```SPARQL
  user:1234567 :order/:items/:sku ?products.
```
* la liste des produits commandés pour tous les utilisateurs
```SPARQL
  ?users :order/:items/:sku ?products.
```
* la liste des produits les plus commandés et les plus vues
```SPARQL
  [] :order/:items ?items.
  ?items :sku/:views ?nbViews.
```
* la liste des produits spécifiques à un utilisateur vs. toutes les instances.
* la liste des produits les **[plus|moins]** vues sur l'ensemble des données, ou un sous ensemble définit par des users
 * groupé par date (semaine,mois,année)
 * groupé par utilisateur
* la liste des produits voisins à un produit (comment déterminer la proximité?)


* TODO
```SPARQL
  ?users :order/:items ?item.
    ?item :childOf category:Lait; 
          :withDetails/:notIn :BIO,:Local
```

# Workflow, 
1. générer des triplets RDF avec le contenu de la database, on utilisera
 * [@antoniogarrote/rdfstore-js](https://github.com/antoniogarrote/rdfstore-js)
 * http://socket.io/
 * [@rorymadden/angular-login](https://github.com/rorymadden/angular-login)

3. loader les triplets,
4. questionner les triplets en SPARQL
 * trouver de nouvelles inférences
 * relation entre produits, users, recettes
 * révéler la qualité d'un produits, d'une boutique, d'une personne
5. Vérifier comment le live update impacte la mise à jour de l'index TripletStore, 
 * combien de temps consommer ?
 * combien de mémoire consommer ?

# Plus de ressources
* http://magnode.org/
* meta data d'un texte http://new.opencalais.com/
* convert JS Object to RDF https://github.com/webr3/js3
* rdf lib for javascript https://github.com/webr3/rdfa-api