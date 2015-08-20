# La connaissance améliore la qualité 
L'objet de ce document est de pouvoir déterminer un graph complémentaire à notre database [mongodb](http://www.mongodb.org/). Ce graph doit avoir la qualité que [mongodb](http://www.mongodb.org/) n'a pas, c'est-à-dire parcourir les chemins créés par les données et inférer des nouvelles propositions d'informations. Ces nouvelles propositions d'informations doivent nous aider à améliorer la qualité. Une meilleure connaissance du contenu peut:
* simplifier l'expérience utilisateur,
* améliorer la qualité d'une boutique,
* améliorer la description d'un produit,
* aider le commerçant à choisir le meilleur prix pour un produit.

## Pourquoi ne pas directement implémenter des fonctions de statistiques dans un service?
Le service et les fonctions de statistique sont une manière rapide et efficace de questionner la base de données. Le problème de cette méthode c'est son manque de liberté. En dehors d'une tâche spécifique, aucune information supplémentaire n'est disponible. Le graph a cette particularité de pouvoir aborder les données depuis n'importe quel chemin avec un langage simple ([SPARQL toturial](http://sparql-playground.isb-sib.ch/)), alors que mongodb est limité au document et à sa structure.

## La solution avec le graph de données, 
Pour l'instant chaque objet de la base (commande, utilisateur, produit, boutique, etc.) a une réalité figée, comme une photo. Il est nécessaire de faire émerger un mouvement, une dynamique entre toutes ces entités sans pour autant prédéterminer les scénarios possibles. C'est l'idée principale du couplage dynamique entre mongodb et un graph.

Le scope des données concerne:
* le graph est complémentaire il offre un minimum de redondance avec notre base mongodb,
* le contenu d'un produit et son activité dans le temps,
* le contenu d'une boutique et son activité dans le temps,
* l'activité des utilisateurs
 * login, likes, commandes, produits vues|commandés, etc, commentaires, ... 
 * déterminer un Karma par utilisateur (nb orders, nb comments validated by others, nb likes, etc.)

## quelques use cases de réflexion pour nous aider à dessiner un premier modèle du graph
On utilisera ici un pseudo NLP traduit en SPARQL  
* la liste des produits commandés d'un utilisateur
```SPARQL
  user:1234567 :order/:items/:sku ?products.
```
* la liste des produits commandés pour tous les utilisateurs
```SPARQL
  ?users :order/:items/:sku ?products.
```
* la liste des produits les plus commandés et les plus vus
```SPARQL
  [] :order/:items ?items.
  ?items :sku/:views ?nbViews.
```
* la liste des produits spécifiques à un utilisateur vs. toutes les instances.
* la liste des produits les **[plus|moins]** vus sur l'ensemble des données, ou un sous ensemble 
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