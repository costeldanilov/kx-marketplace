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

   Selon le contexte du ticket, ne laisse pas pour la fin du projet :
   - **les cas d'usage** : deux ou trois situations réelles, racontées du point de vue de l'utilisatrice ;
   - **les mots du métier** : ce que veut dire chaque mot clé de la fiche (par exemple « historique ») ;
   - **les données** : ce qu'on collecte, ce qu'on enregistre, ce qui est obligatoire ;
   - **le stockage**, dit avec les mots de l'utilisatrice : où vivent ses données aujourd'hui, où elles vivront demain, et ce qui se passe si l'appareil est perdu ;
   - **le RGPD**, dès qu'il y a des données personnelles : pourquoi on les garde, combien de temps, qui y accède, comment on les supprime.

   - **la sécurité**, dite elle aussi avec les mots de l'utilisatrice : qui peut ouvrir l'application, et comment ses données sont protégées, sur l'appareil comme dans la sauvegarde. Le détail viendra au plan d'implémentation.

   À cette étape, ne parle pas de technique : ni pile, ni base de données, ni architecture. L'épic dit quoi et pourquoi ; le comment vient avec le code.

   Règles du dialogue :
   - une seule question à la fois, et tu attends la réponse ;
   - chaque question vient avec ta réponse recommandée et sa raison ;
   - ne pose jamais une question dont la réponse est déjà dans la fiche ;
   - chaque réponse « plus tard » ou « pas dans cette épic » rejoint tout de suite la liste de ce qu'on ne fait pas, et tu la rappelles en une ligne ;
   - arrête-toi quand les points importants sont tranchés, ou quand l'artisan dit « assez ».
4. **Maquettes**, si l'épic touche des écrans. Propose-les avant de rédiger : une maquette approximative vaut mieux que des allers-retours avec l'utilisatrice ou le designer.
   - Demande d'abord le design system adapté au contexte : couleurs, polices, thème moderne ou classique, et les couleurs de la marque si elle en a.
   - Dessine au moins les écrans clés de l'épic, avec des données inventées : une page HTML statique par écran, dans le dossier `docs/maquettes/` du produit.
   - Les données doivent s'y lire d'un coup d'œil : leur organisation compte plus que la décoration.
   - L'artisan valide ou corrige chaque écran, comme le reste.
5. Rédige l'épic avec les réponses de l'artisan :
   - un titre court ;
   - **Pourquoi et pour qui** ;
   - **Cas d'usage** ;
   - **Ce que l'épic couvre**, avec les mots du métier définis ;
   - **Données et stockage**, et **RGPD** s'il y a des données personnelles ;
   - **Sécurité** : l'accès à l'application et la protection des données ;
   - **Maquettes** : le lien vers chaque écran et le design system retenu ;
   - **Questions ouvertes**, en dernier : ce qui n'est pas tranché, les hypothèses non vérifiées, les précisions à demander plus tard. Rien de cela n'empêche de démarrer : on ne passe pas une semaine à tout spécifier.
   - **Ce qu'on ne fait pas** : jamais vide. Chaque point dit ce qui est exclu et, s'il y a lieu, quand il viendra. C'est la consigne de l'agent qui codera : il suit le chemin tracé, il ne cherche pas le sien ;
   - **Décisions prises** pendant le dialogue.
6. **Mesure le chantier** avant l'aperçu. Si l'épic est trop large pour avancer sans risque de refonte, dis-le et propose de la découper en lots. Chaque lot doit pouvoir être vérifié seul contre ses critères d'acceptation. L'artisan décide du découpage.
7. Montre l'aperçu du ticket tel que l'artisan le lira sur GitHub :
   - le titre, puis le corps, rendus en markdown dans ta réponse : titres, listes, gras ;
   - jamais dans un bloc de code, jamais en markdown brut ;
   - jamais la commande `gh` : c'est un détail technique, pas ce que l'artisan valide.
8. Laisse l'artisan corriger. Reprends l'aperçu jusqu'à ce qu'il soit d'accord.
9. Attends un « oui » explicite. Sans lui, n'écris rien.
10. Crée l'issue avec `gh`, puis donne son numéro et son lien.

Le ticket est vivant : il pourra bouger et corriger sa trajectoire. Ce qui compte, c'est qu'il permette de démarrer sans se perdre.
