# Virement bancaire
Première motivation; Implémenter une solution de compte client avec le paiement par virement bancaire pour éviter les frais de transaction de 3% de stripe. 
Autre motivation; Le compte commercial pour la boutique est aussi important pour des raisons juridiques évidentes (le commerçant doit pouvoir en tout temps connaître l'état de son compte commercial ainsi que les derniers transferts sur compte bancaire). 
* le provisionnement n'est valable que pour le compte client
* le provisionnement peut être effectué par virement bancaire et par BTC
* les montants du compte commercial sont toujours en CHF
* lors du paiement d'une commande, le provisionnement est couplé à la carte bancaire. Ceci dans le but:
 * assurer une sécurité/légitimité au compte client
 * assurer qu'il y a assez d'argent pour le two-step-payment
* Il faut noter que *cette fonctionnalité pourrait être incompatible avec [connect marketplace](https://stripe.com/connect) de stripe*. 

Structure du compte commercial (valable pour un client ou une boutique)
```
Account
==============
account_amount
account_amount_cs
when
credit:[{
  amount
  when
  ref
}]
debit:[{
  amount
  when
  oid
}]
```
> Le champ ```account_amount_cs``` = HASH(account_amount+when+private_key)

Le débit de ```account_amount``` est réalisé **uniquement par le paiement d'une commande**
Le crédit de ```account_amount``` est réalisé par :
* le refund d'une commande qui a utilisé un montant provenant de ```account_amount```
* le retour d'une consigne
* le virement bancaire

Ceci implique que dans la commande, on ajoute aux données de paiement une valeur de ```account_amount``` 

## L'implémentation dans le flow de paiement
### les api concernées par le calcul du montant
 * order.getTotalPrice() ```// sum(item.valid)+shipping+gateway+(provisioning||0)```
 * order.getSubTotal()   ```// sum(item.valid) ```
 * order.getShippingPrice()  

On souhaite étendre ces api pour prendre en compte:
* **la valeur utilisé dans le compte client**
* **la valeur des codes promo/cadeau**


#### Le format de la facture lorsque que le solde du compte client est suffisant
```
* ...
* 1x Lune Rousse 2012 (sec) (5dl) 8.90 CHF 
* 1x Confiture de fraises (500gr) 9.00 CHF 
* 1x Spaghettine (500gr) 7.90 CHF 
* ------------------
* Sous total  78.00 CHF
* Frais de livraison 10 CHF
* ------------------
* Total facturé 90.55 CHF
* Paiement par virement bancaire(1)  90.55 CHF 
* Frais de transaction 0.65% (2) 0.60 CHF
* ------------------
* Montant total 91.15 CHF
*

(1) il vous reste encore 123.45 CHF sur votre compte privé, 
    vous pouvez alimenter votre compte avec un nouveau virement bancaire
(2) les frais de transaction sont diminué mais existe encore cliqué ici 
    pour voir comment les frais de transaction sont calculés
```

#### Le format de la facture lorsque que le solde du compte client est _insuffisant_
```
* ...
* 1x Lune Rousse 2012 (sec) (5dl) 8.90 CHF 
* 1x Confiture de fraises (500gr) 9.00 CHF 
* 1x Spaghettine (500gr) 7.90 CHF 
* ------------------
* Sous total  78.00 CHF
* Frais de livraison 10 CHF
* ------------------
* Total facturé 90.55 CHF
* Paiement par virement bancaire(1)  40.00 CHF 
* ------------------
* Total pour mastercard 50.55 CHF
* Frais de transaction (2) 1.55 CHF
* ------------------
* Montant total 92.10 CHF
*
```

#### Concernant les frais de transaction
Les frais de transaction se découpent de la manière suivante :

1. ils correspondent aux frais de votre carte de crédit dans le cas où celle-ci couvre un solde insuffisant de votre compte client ou prend en charge une augmentation de la facture liée aux produits à la coupe.
2. ils correspondent à des frais administratifs minimes liés à la gestion des paiements en lien avec votre compte client.


>Nous avons décidé d'utiliser la transaction visa/mastercard (donc impliquant les frais de transaction)  même si tout était payé par virement bancaire, parce que:
* le montant de la facture est provisoire jusqu'à la livraison, le montant final peut être supérieur la valeur prévue initialement (visa/mc nous permet de garantir ce paiement)
* le fait d'enregistrer une carte est une garantie pour nous, et le client
* lors du paiement il n'y a peut être pas assez d'argent sur le compte client, la carte de crédit paiera la différence et on garanti que le solde n'est jamais négatif
* le fait d'utiliser visa/mastercard dans tous les cas nous permet d'ajouter d'autres système comme les bitcoin, les giftcards, les coupons,  qui n'ont pas la possibilité de fonctionner en 2-steps paiement (1 authorization, 2-capture)
* les frais sont minimum 0.30 + 2.9% du delta, on peut dire qu'avec 0.60 CHF on couvre tjrs les frais


L'implémentation doit respecter le flow de paiement suivant:
![payment process](http://g.gravizo.com/g?
  digraph G {
    size="10,10";
    create;
    create -> reserved [weight=8, label="auth"];
    create -> failure [label="voided",color="black"];
    reserved -> failure [label="voided",color="black"]
    reserved -> partial [label="auth"];
    partial -> fulfilled [label="paid"];
    fulfilled -> failure [label="refund", color="red"];
    fulfilled -> fulfilled [label="partial_refund", color="red"];
  }
)

## Transfert d'argent

* générer numéro de référence pour BVR (000+UID+MOD10)
* utiliser le relevé de compte quotidiens au format ISO200022 (XML CAMT.054)  
* utilisation du bitcoin https://www.blocktrail.com/api/docs/lang/nodejs#creating_wallets