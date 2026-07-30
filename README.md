# axelmov74.github.io

Racine du site développeur, servie par GitHub Pages sur `https://axelmov74.github.io/`.

Ce dépôt existe pour héberger **`app-ads.txt`**, que les régies publicitaires
exigent à la racine du domaine déclaré comme site développeur sur le Play Store.
Un sous-chemin (`/leftorright-privacy/app-ads.txt` par exemple) n'est jamais
consulté par les robots : seule la racine compte.

## app-ads.txt

Le fichier déclare quelles régies sont autorisées à vendre l'inventaire
publicitaire des applications. Sans lui, une partie des annonceurs refuse
d'enchérir, ce qui fait baisser les revenus.

Format de chaque ligne (norme IAB) :

```
<domaine de la régie>, <identifiant éditeur>, <DIRECT ou RESELLER>, <ID de certification>
```

La ligne actuelle correspond au compte AdMob `pub-9463927338369434`.

Pour vérifier qu'AdMob l'a bien prise en compte : console AdMob →
**Applications** → **Afficher tout** → onglet **app-ads.txt**. Le crawler passe
sous 24 h à quelques jours après la publication de l'application.

## Applications concernées

- **Left or Right** — le site développeur déclaré dans la fiche Play doit
  pointer vers ce domaine pour que le fichier soit associé à l'application.
