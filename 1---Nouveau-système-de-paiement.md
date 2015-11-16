
Ce document décrit la liste des besoins à développer concernant l'extension du système de paiement et de son fonctionnement avec les boutiques. Le graphique ci-dessous décrit le «flow» simplifié du processus de paiement pour une commande. Chaque ajout de fonctionnalité de paiement doit répondre à ce processus générique. Chaque changement d'état déclenche un événement propre.  
![payment process](http://g.gravizo.com/g?
  digraph G {
    size="40,40";
    create;
    create -> reserved [weight=8, label="auth"];
    create -> failure [label="voided",color="black"];
    reserved -> failure [label="voided",color="black"]
    reserved -> partial [label="auth"];
    partial -> fulfilled [label="paid"];
    partial -> fulfilled [weight=-1,color="blue",label="invoice"];
    fulfilled -> fulfilled [weight=-1,color="blue",label="paid"];
    fulfilled -> failure [label="refund", color="red"];
    fulfilled -> fulfilled [label="partial_refund", color="red"];
  }
)

Un aperçu des données de paiement 
```
Payment data
==============
order_subtotal
--------------
coupon_1
coupon_2
--------------
depot_fee_1(+)
depot_fee_2(-)
--------------
shipping_fees
account_amount
tx_fees
total
--------------
```

# 1. Virement bancaire
Implémenter une solution de paiement par virement bancaire pour éviter les frais de transaction de 3% de stripe. 
* il faut déterminer si ce mode de paiement est exclusif, c'est à dire, si le paiement par provisionnement peut être complété par un paiement par carte bancaire.
 * oui il le doit! 
* *cette fonctionnalité pourrait être incompatible avec [connect marketplace](https://stripe.com/connect) de stripe*

> Le virement bancaire est maintenant lié au développement du compte commercial pour le client et le vendeur. Il est considéré comme un wallet, on peut lire quelques détails [ici](1.1---Création-du-compte-commercial)

## 1.1 Utilisation d'un compte bitcoin (A)
Une manière d'utiliser le virement bancaire est le passage à la crypto-monnaie Bitcoin. En effet il est très facile de provisionner le compte client en CHF par une transaction en BTC. 
* quel système utiliser pour effectuer des transactions BTC. *En effet le problème principale du bitcoin reste de savoir ou l'on peut les stocker!*
* la fluctuation du cours est-elle trop risquée pour l'utilisateur?
 * depuis [2015 le BTC est stable](http://bitcointicker.co/), et s'il «résiste» à la pression générale, il a de bonne chance d'être sous évalué.
* comment calculer le montant d'une facture en fonction du cours actuel?
Le bitcoin implique beaucoup de questions, mais son efficacité est indiscutable, il faut absolument le développer pour karibou.


# 2. Coupon réduction, hypothèses
Le système de coupon est vaste et comprend beaucoup de variation dans son application. Il faudra choisir par quelle partie il faudra commencer. Un panorama des possibilités:
* un coupon concerne une réduction en pourcentage, un montant ou une fonctionnalité, ex:
 * 10%, 10CHF, ou livraison gratuite
* un coupon peut être valable N fois pour M personnes! comprendre:
 * une et une seule personne peut utiliser 1..N fois le coupon
 * ou plusieurs personnes peuvent utiliser 1..N fois le coupon
* **ou un coupon peut être valable N fois** c'est plus simple
 * c'est à dire que les N première utilisations sont valides, même si c'est le même utilisateur 
* un coupon a une date de validité, N jours, N semaines, N mois, N années 
* un coupon peut s'appliquer à tous les produits ou une boutique en particulier
* un coupon peut être cumulé avec un autre coupon

# 3. Tarif livraison flexible [DONE]
Le prix de la livraison est variable en fonction de plusieurs critères. Il s'agit pour nous d'assumer une partie du coût de la livraison pour améliorer notre service. 
* code [#17](../issues/17)
* A partir d'un montant, nous pouvons offrir une réduction sur la livraison
 * à partir de 145.- elle coûte **X% de moins**
 * à partir de 180.- elle coûte **Y% de moins**
 * la fonction qui permet d'obtenir ces seuils est évidemment lié à notre business modèle.
* La livraison canton coûte plus chère. En effet, le volume de livraison ne permet pas de financer un circuit en dehors de la ville (zone hyper centre)
 * selon le numéro postal, un tarif est attribué.


**Aussi,** nous ne pouvons pas livrer à vélo certaines communes du canton. Pour améliorer notre offre, on pourrait appliquer un système de commande groupée qui mutualiserait la livraison en voiture. 
>L'exemple d'une livraison au Grand-Lancy, le coût de la livraison avec un conducteur est de ~50.-. On pourrait mutualiser cette course de la manière suivante:
* si 10 personnes passent une commande la livraison ne coûterais que 5.- [ 50% moins cher ]
* on peut cumuler cette solution avec le principe premier, à partir de 145.- la livraison est encore diminuée de 50% (**si** 5.- **alors** 2.5)

# 4. Gérer les consignes par boutique, hypothèses
Dans un souci écologique, nous voulons réutiliser un maximum d’emballage. Afin d'éviter un gaspillage nous vous recommandons de nettoyer les bouteilles, sacs et autres emballages et ensuite les remettre dans le sac que vous rendrez au coursier à vélo. **Votre sac doit indiquer clairement votre nom/prénom pour être géré par le système**. Le «processus» est décrit de la manière suivante:

TODO (en ébauche, c'est encore a développer)
* une consigne s'applique toujours à un emballage [??]
* chaque boutique peut créer N emballages consignés, 
 * l'emballage est définit par son prix et le nombre en circulation
* l'emballage est associé à un produit ou (exclusif) une commande 
* le montant finale de la commande est calculé avec l'ensemble des emballages consignés associés
* dans l'historique du compte client figure l'écriture de la consigne remboursée
* l'historique du compte client est aussi affiché dans le détail d'une commande en cours
* lorsqu'un emballage est retourné la consigne est remboursée sur le compte du client
 * ceci implique que le montant disponible sur compte client peut être utilisé lors de la prochaine commande [cf 1. virement bancaire]! 
* qui est responsable de valider le retour de la consigne?
 * seule la boutique est responsable?
 * la double vérification, boutique et karibou team?
 * que se passe-t-il lorsque il y a un retour mais pas la validation dans le système [c'est du vol]?
 * l'utilisation d'un lecteur de qrcode est obligatoire et évite les problèmes ??
  * dans ce cas il faut imprimer des étiquettes , etc...

# 5. Gérer le paiement des boutique de manière automatique
* If faut régler la portée juridique de ce point.
* *c'est prioritaire, ça peut remettre en question le [1. virement bancaire](#1. virement bancaire)*
la solution la plus simple est la suivante:

>Lors de la création d'une boutique chez karibou.ch, nous créons pour vous un compte de commerçant. Dès que la marchandise préparée est livrée chez le client, nous créditons le jour même sur votre compte de commerçant le montant de la vente (en soustrayant la provision de vente karibou.ch). L’argent sur votre compte de commerçant est automatiquement transféré sur votre compte bancaire une fois par mois. *De plus, vous pouvez procéder en tout temps, de manière autonome et sans préavis, à des transferts d’argent depuis votre compte de commerçant sur votre propre compte bancaire.*

* implémenter l'historique des transfert dans le compte de la boutique
* sécuriser par chiffrage le contenu de chaque compte commerçant 

![transfert historic](http://www.ucarecdn.com/a522db49-22de-47c2-9754-fc66e8bfe491/-/resize/600/transfertstripe.png)

# 6. Gérer la commission par boutique [DONE]
Notre «business modèle» s'adapte a la réalité économique d'une boutique. Le % de commission pour Karibou doit aussi être attaché à celle-ci. Pour l'instant ce % de commission est commun à tous le monde, c'est une solution simple et adaptée au démarrage du projet.
* code [#18](../issues/18)

> Le virement bancaire est maintenant lié au développement du compte commercial pour le client et le vendeur. Il est considéré comme un wallet, on peut lire quelques détails [ici](1.1---Création-du-compte-commercial)

