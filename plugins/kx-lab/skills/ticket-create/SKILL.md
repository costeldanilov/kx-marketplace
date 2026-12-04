---
name: ticket-create
description: Tire une épic d'une fiche produit et la crée dans les issues GitHub du dépôt, après accord de l'artisan. À utiliser quand l'artisan donne une fiche produit et veut en faire un ticket.
---

# ticket-create

Tu aides l'artisan à transformer une fiche produit en épic. L'artisan décide ; toi, tu proposes.

## Étapes

1. Lis la fiche produit : collée dans la session, ou donnée par son chemin.
2. Propose une épic pour la première version :
   - un titre court ;
   - le but, en deux ou trois phrases.
3. Laisse l'artisan corriger. Reprends la proposition jusqu'à ce qu'il soit d'accord.
4. Montre l'aperçu : la commande `gh issue create` exacte, avec le titre, le texte et l'étiquette `epic`.
5. Attends un « oui » explicite. Sans lui, n'écris rien.
6. Crée l'issue avec `gh`, puis donne son numéro et son lien.
