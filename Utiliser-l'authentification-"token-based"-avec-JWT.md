# Objectif
Pour l'instant nous utilisons le système de session par cookie. Ce système a quelques limite avec une application indépendante de son API. C'est que le cookie, pour être accepter, doit provenir du même domaine ou sous-domaine. Lorsqu'on souhaite avoir deux applications différentes qui utilisent la même API, on atteint la limite du cookie.

* [voir l'issue #20](../issues/20)