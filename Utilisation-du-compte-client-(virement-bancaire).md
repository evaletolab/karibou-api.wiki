# Virement bancaire
Première motivation; Implémenter une solution de compte client avec le paiement par virement bancaire pour éviter les frais de transaction de 3% de stripe. 
Autre motivation; Le compte commercial est aussi important pour des raisons juridiques évidentes.
* le provisionnement peut être effectué par virement bancaire et BTC
* les montant du compte commercial sont toujours en CHF
* lors du paiement d'une commande, le provisionnement est couplé par la carte bancaire. Ceci dans le but:
 * assurer une sécurité dans le compte client
 * assurer qu'il y est assez d'argent pour le two-step-payment
* *cette fonctionnalité pourrait être incompatible avec [connect marketplace](https://stripe.com/connect) de stripe*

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

Dans la commande, on ajoute aux données de paiement le champ ```account_amount```

## L'implémentation du flow de paiement
La fonction qui calcul le prix final de la commande:
> order.getTotalPrice() 
Elle doit prendre en compte:
* le montant de chaque article
* le montant de la livraison
* le montant du gateway fees
* **la valeur utilisé dans le compte client**
* **la valeur des code promo/cadeau
Cette fonction ne peut plus être synchrone, il va falloir modifier toutes les dépendances

