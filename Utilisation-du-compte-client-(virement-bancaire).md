# Virement bancaire
Première motivation; Implémenter une solution de compte client avec le paiement par virement bancaire pour éviter les frais de transaction de 3% de stripe. 
Autre motivation; Le compte commercial est aussi important pour des raisons juridiques évidentes.
* le provisionnement peut être effectué par virement bancaire et BTC
* les montant du compte commercial sont toujours en CHF
* lors du paiement d'une commande, le provisionnement est couplé par la carte bancaire. Ceci dans le but:
 * assurer une sécurité dans le compte client
 * assurer qu'il y est assez d'argent pour le two-step-payment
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

Dans la commande, on ajoute aux données de paiement le champ ```account_amount```

## L'implémentation dans le flow de paiement
### les api concernées par le calcul du montant
 * order.getTotalPrice() ```// sum(item.valid)+shipping+gateway+(provisioning||0)```
 * order.getSubTotal()   ```// sum(item.valid) ```
 * order.getShippingPrice()  

On souhaite étendre ces api pour prendre en compte:
* **la valeur utilisé dans le compte client**
* **la valeur des code promo/cadeau**


Le format de la facture est modifié
```
* 1x Jambon persillé (~150gr) 7.50 CHF 
* 1x Lune Rousse 2012 (sec) (5dl) 8.90 CHF 
* 1x Confiture de fraises (500gr) 9.00 CHF 
* 1x Spaghettine (500gr) 7.90 CHF 
* ------------------
* Sous total  78.00 CHF
* Frais de livraison 10 CHF
* ------------------
* Total à payer 90.55 CHF
* Avoir sur mon compte 124.55 CHF 
* ------------------
* Total 0 CHF
* Frais de transaction 0.30 CHF
* ------------------
* Montant total 90.85 CHF
*
*
```