# moulesmile
## Hiboutik (caisse certifiée)

- La caisse (`caisse.html`) envoie chaque encaissement à Hiboutik via la fonction `envoyerVenteHiboutik`.
- Les ventes envoyées par la caisse arrivent **en attente** dans Hiboutik (ventes « parked ») : elles peuvent être modifiées ou supprimées tant qu'elles ne sont pas validées.
- Une vente validée ne se supprime pas : il faut une vente inverse (annulation).
- La caisse n'envoie pas le taux de TVA : il est celui réglé pour chaque produit dans Hiboutik.
- Le compte Hiboutik était en mode démo (100 ventes maximum) : il faut le passer en mode réel pour que les ventes soient validées.
