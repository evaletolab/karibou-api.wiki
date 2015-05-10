Ce document décrit la liste des besoins à développer concernant l'extension du système de paiement et de son fonctionnement avec les boutiques. Le graphique ci-dessous décrit le «flow» simplifié du processus de paiement. Chaque ajout de fonctionnalité de paiement doit répondre à ce processus générique:
![payment process](http://g.gravizo.com/g?
  digraph G {
    create;
    create -> reserved [weight=8, label="auth"];
    create -> failure [label="voided",color="black"];
    reserved -> failure [label="refund",color="red"]
    reserved -> fulfilled [label="paid"];
    fulfilled -> failure [label="refund", color="red"];
    fulfilled -> fulfilled [label="partial_refund", color="red"];
  }
)
# 1. Virement bancaire
Implémenter une solution de paiement par virement bancaire pour éviter les frais de transaction de 3% pour stripe. 
* il faut déterminer si ce mode de paiement est exclusif, c'est à dire, si le paiement par provisionnement peut être complété par un paiement par carte bancaire. Ou si virement bancaire est mode de paiement suffisant en soi?
* *cette fonctionnalité pourrait être incompatible avec [connect marketplace](https://stripe.com/connect) de stripe*

## 1.1 Utilisation d'un compte bitcoin
Une manière d'utiliser le virement bancaire est le passage à la crypto-monnaie Bitcoin. En effet il est très facile de provisionner un compte en Bitcoin et de l'utiliser comme porte-monnaie pour Karibou. Il pourrait contenir tous les mouvements positif et négatif (remboursements, retours de consigne, paiements) 
et serait sécurisé. 
* ou stocker le wallet (chez stripe)?
* les transactions sont-elles en $ ($ pour stripe, CHF pour coinbase)
* la fluctuation du cours est-elle trop risquée pour l'utilisateur?
* comment calculer le montant d'une facture en fonction du cours actuel?
Le bitcoin implique beaucoup de questions, mais son efficacité est indiscutable, il faut peut être en discuter avec la communauté BTC à Genève.

# 2. Coupon réduction
Le système de coupon est vaste et comprend beaucoup de variation dans son application. Il faudra choisir par quelle partie il faudra commencer. Un panorama des possibilités:
* un coupon concerne une réduction en pourcentage, un montant ou une fonctionnalité, ex:
 * 10%, 10CHF, ou livraison gratuite
* un coupon peut être valable N fois pour M personnes! comprendre:
 * une et une seule personne peut utiliser 1..N fois le coupon
 * ou plusieurs personnes peuvent utiliser 1..N fois le coupon
* un coupon a une date de validité, N jours, N semaines, N mois, N années 
* un coupon peut s'appliquer à tous les produits ou une boutique en particulier
* un coupon peut être cumulé avec un autre coupon

# 3. Tarif livraison flexible
Le prix de la livraison est variable en fonction de plusieurs critères. Il s'agit pour nous d'assumer une partie du coût de la livraison pour améliorer notre service.
* A partir d'un montant, nous pouvons offrir une réduction sur la livraison
 * à partir de 145.- elle coûte 5.-
 * à partir de 180.- elle coûte 2.-
 * la fonction qui permet d'obtenir ces seuils est évidemment lié à notre business modèle.

**Aussi,** nous ne pouvons pas livrer à vélo certaines communes du canton. Pour améliorer notre offre, on pourrait appliquer un système de commande groupée qui mutualiserait la livraison en voiture. L'exemple d'une livraison au Grand-Lancy, le coût de la livraison avec un conducteur dédié est de 50.-. On pourrait mutualiser cette course de la manière suivante:
* si 10 personnes passent une commande la livraison ne coûterais que 5.- [ 50% moins cher ]
* on peut cumuler cette solution avec le principe premier, à partir de 145.- la livraison est encore diminuée de 50% (**si** 5.- **alors** 2.5)

# 4. Gérer les consignes par boutique
Dans un souci écologique, nous voulons réutiliser un maximum d’emballage. Afin d'éviter un gaspillage nous vous recommandons de nettoyer les bouteilles, sacs et autres emballages et ensuite les remettre dans le sac que vous rendrez au coursier à vélo. **Votre sac doit indiquer clairement votre nom/prénom pour être géré par le système**. Le «processus» est décrit de la manière suivante:

TODO (en ébauche, c'est encore a développer)
* une consigne s'applique toujours à un emballage [??]
* chaque boutique peut créer N emballages consignés, 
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


