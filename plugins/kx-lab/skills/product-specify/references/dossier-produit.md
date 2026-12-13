# Le dossier du produit

Partagé par `product-specify` et les skills `issue-*`.

Dans ces skills, « la fiche produit » désigne un dossier, toujours rangé de la même façon, dans `docs/produit/` du produit :

```text
docs/produit/
  README.md                  l'index : les modules, leur statut, les versions en une ligne, les liens ; lu en premier
  vue-du-ciel.md             pour qui, le problème, le périmètre et ce qu'on ne fait pas, les règles qui valent partout (données, stockage, RGPD, sécurité), le design system
  journal-des-decisions.md   le journal produit, un seul pour tout le produit
  modules/<module>/spec.md   un module : ses cas d'usage, ce que chaque version lui apporte, ce qu'il ne fait pas
  artefacts/                 ce qui illustre : maquettes, parcours, matrice des cas d'usage
```

- **Minimal au départ** : `README.md`, `vue-du-ciel.md` et `journal-des-decisions.md`. Un module ou un artefact n'apparaît que quand on en a besoin.
- **On lit l'index d'abord**, puis le module concerné, et rien d'autre si ce n'est pas utile.
- **Un module** regroupe des gestes qui vont ensemble du point de vue de l'utilisatrice (« les fiches clientes », « les rendez-vous »). Il reste vu du ciel : le détail d'un geste va dans son issue.
- **Une issue renvoie** au module et à la version par leur chemin (`docs/produit/modules/fiches-clientes/spec.md`, version V1).
- **Seul `product-specify` écrit ce dossier**, par une branche et une PR.
- Le vocabulaire du métier, s'il grandit, va dans un module ou dans la vue du ciel ; ce que le produit choisit de faire va au journal.
