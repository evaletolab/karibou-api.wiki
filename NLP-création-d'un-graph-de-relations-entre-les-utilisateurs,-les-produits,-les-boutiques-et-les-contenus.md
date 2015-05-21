# La qualité 
L'objet de ce document est de pouvoir déterminer l'étendu des relations que l'on peut créer dans les données à disposition. Ces relations doivent aider à améliorer la qualité du projet, des produits, des boutiques. Le scope des données concerne:
* l'activité des utilisateurs, login, likes, commandes (fréquence, produits, etc), commentaires,  
* le contenu d'un produit et son activité dans le temps
* le contenu d'une boutique et son activité dans le temps


# Workflow, 
1. générer des triplets RDF avec le contenu de la database
3. loader les triplets,
4. questionner les triplets en SPARQL
 * trouver de nouvelles inférences
 * relation entre produits, users, recettes
 * révéler la qualité d'un produits, d'une boutique, d'une personne

# Ressources
* http://magnode.org/
* meta data d'un texte http://new.opencalais.com/
* convert JS Object to RDF https://github.com/webr3/js3
* rdf lib for javascript https://github.com/webr3/rdfa-api
