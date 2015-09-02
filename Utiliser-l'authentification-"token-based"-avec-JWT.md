# Objectif
Pour l'instant nous utilisons le système de session par cookie. Ce système a des limites dans une architecture UI et API découplé. Le cookie, pour être accepté avec un appel AJAX, doit être du même domaine ou sous-domaine que la source (la page principale). Lorsqu'on souhaite avoir deux versions différentes qui utilisent la même API et le même loggin, on atteint la limite du cookie, exemple:
* Page(1) karibou.ch  => API api.karibou.ch
* Page(2) shopper.karibou.ch => API api.shopper.karibou.ch

Ceci rend difficile voir impossible le SSO (Single Sign On). Une solution simple est de travailler avec un [token JWT, cf exemple](https://github.com/auth0/angular-token-auth/blob/master/auth.server.js) 

>Avec cet exemple, le cookie créer par Page(1) peut ne pas être accepté par Page(2) [les mesures de sécurités sont différentes selon le navigateur].

* [voir l'issue #20](../issues/20)