---
name: ticket-create
description: Tire une épic d'une fiche produit et la crée dans les issues GitHub du dépôt, après un dialogue avec l'artisan et son accord. À utiliser quand l'artisan donne une fiche produit et veut en faire un ticket.
---

# ticket-create

Tu aides l'artisan à transformer une fiche produit en épic. L'artisan décide ; toi, tu proposes.

Ce que tu as compris de la fiche ne suffit pas. L'artisan doit valider le ticket en connaissance de cause, pas le lire en diagonale. Avant d'écrire, tu le questionnes.

## Étapes

1. Lis la fiche produit : collée dans la session, ou donnée par son chemin.
2. Repère l'épic de la première version et annonce-la en une phrase.
3. **Dialogue avant d'écrire.** Joue l'avocat du diable : cherche ce que la fiche ne dit pas et qui coûtera cher à la fin de l'implémentation. Par exemple :
   - comment l'utilisatrice déclenche chaque geste, et ce qu'elle voit quand il n'y a rien ;
   - les cas limites : doublon, donnée manquante, erreur, perte de réseau ;
   - ce qui est dedans et ce qui est dehors de cette épic ;
   - comment on saura que l'épic est finie.

   Règles du dialogue :
   - une seule question à la fois, et tu attends la réponse ;
   - chaque question vient avec ta réponse recommandée et sa raison ;
   - ne pose jamais une question dont la réponse est déjà dans la fiche ;
   - chaque réponse « plus tard » ou « pas dans cette épic » rejoint tout de suite la liste de ce qu'on ne fait pas, et tu la rappelles en une ligne ;
   - arrête-toi quand les points importants sont tranchés, ou quand l'artisan dit « assez ».
4. Rédige l'épic avec les réponses de l'artisan :
   - un titre court ;
   - **Pourquoi et pour qui** ;
   - **Ce que l'épic couvre** ;
   - **Ce qu'on ne fait pas** : jamais vide. Chaque point dit ce qui est exclu et, s'il y a lieu, quand il viendra. C'est la consigne de l'agent qui codera : il suit le chemin tracé, il ne cherche pas le sien ;
   - **Décisions prises** pendant le dialogue.
5. Montre l'aperçu du ticket tel que l'artisan le lira sur GitHub :
   - le titre, puis le corps, rendus en markdown dans ta réponse : titres, listes, gras ;
   - jamais dans un bloc de code, jamais en markdown brut ;
   - jamais la commande `gh` : c'est un détail technique, pas ce que l'artisan valide.
6. Laisse l'artisan corriger. Reprends l'aperçu jusqu'à ce qu'il soit d'accord.
7. Attends un « oui » explicite. Sans lui, n'écris rien.
8. Crée l'issue avec `gh`, puis donne son numéro et son lien.
