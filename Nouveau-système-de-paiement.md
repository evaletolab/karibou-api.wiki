Ce document décrit la liste des besoins à développer concernant le paiement. Le graphique ci-dessous décrit le flow simplifié d'un processus de paiement. Chaque fonctionalité de paiement doit s’insérer dans le processus générique:
![payment process](http://g.gravizo.com/g?
  digraph G {
    create;
    create -> reserved [weight=8, label="auth"];
    create -> failure [label="voided",color="black"];
    reserved -> failure [label="refund",color="red"]
    reserved -> fulfilled [label="paid"];
    fulfilled -> failure [label="refund", color="red"];
  }
)
# 1. Virement bancaire
Implémenter une solution de paiement par virement bancaire pour éviter les frais de transaction de 3% pour stripe. 
* ce mode de paiement utilise le même flow de paiement qui inclus le refund and partial refund 
* il faut déterminer si ce mode de paiement est exclusif, c'est à dire, si le paiement par provisionnement peut être complété par un paiement par carte bancaire.
* *cette fonctionnalité semble être incompatible avec marketplace de stripe*

# 2. Coupon réduction
Le système de coupon est vaste et comprend beaucoup de variation dans son application.
* un coupon peut concerner un pourcentage, un montant ou une fonctionnalité
 * 10%, 10CHF, ou livraison gratuite
* un coupon peut être valable N fois pour M personnes! comprendre:
 * une et une seule personne peut utiliser N fois le coupon
 * ou M personnes peuvent utiliser N fois le coupon
* un coupon a une date de validité, N jours, N semaines, N mois, N années 
* un coupon peut s'appliquer à tous les produits ou une boutique
* un coupon peut être cumulé avec un autre coupon

# 3. Tarif livraison flexible
Le prix de la livraison est variable en fonction de plusieurs critères.
* A partir d'un montant, nous pouvons offrir une réduction sur la livraison
 * à partir de 145.- elle coûte 5.-
 * à partir de 180.- elle coûte 2.-

Nous ne pouvons pas livrer à vélo certaines commune du canton. On pourrait appliquer un système de commande groupée qui mutualiserait la livraison en voiture. L'exemple d'une livraison au Grand-Lancy, le coût de la livraison avec un conducteur dédié est de 50.-. On pourrait mutualiser cette course de la manière suivante:
* si 10 personnes passe une commande la livraison ne coûterais que 5.-
* on peut cumuler cette solution avec le principe précédent, à partir de 145.- la livraison est déduite de 50% (si 5.- => 2.5)

# 4. Gérer les consignes par boutique
Dans un souci écologique, nous vous réutiliser un maximum d’emballage. Afin d'éviter un gaspillage nous vous recommandons de nettoyer les bouteilles, sacs et autres emballages et ensuite les mettre dans le sac que vous rendrez au coursier à vélo. Votre sac doit indiquer clairement votre nom/prénom pour être géré par le système. Le flow est décrit de la manière suivante:

TODO (le flow est a développer, ici c'est une ébauche)
* une consigne s'applique toujours à un emballage [c'est vrai??]
* chaque boutique peut créer un emballage consigné, 
 * l'emballage est définit par son prix et le nombre en circulation
* l'emballage est associé à un produit ou (exclusif) une commande 
* le montant finale de la commande est calculé avec l'ensemble des emballages consignés associés
* lorsqu'un emballage est retourné la consigne est remboursée sur le compte du client
 * ceci implique que le montant disponible sur compte client peut être utilisé lors de la prochaine commande [cf 1. virement bancaire]! 
* qui est responsable de valider le retour de la consigne?
 * seule la boutique est responsable?
 * la double vérification, boutique et karibou team?
 * que se passe-t-il lorsque il y a un retour mais pas la validation dans le système [c'est du vol]?
 * l'utilisation d'un lecteur de qrcode est obligatoire et évite les problèmes ??
  * dans ce cas il faut imprimer des étiquettes , etc...

# 5. Gérer le paiement des boutique de manière automatique
Pour avoir un vrai marketplace il faut que le transfert d'argent entre le client et toutes les boutiques concernées par une commande soit géré par un ayant droit [selon la loi bancaire de la FINMA]. L'implémentation de cette partie est complexe et nécessite une relation différente avec chaque vendeur.
* TODO à faire pour fin 2015
* *ceci semble remettre en question le [1. virement bancaire](#1. virement bancaire)*


