# Les gabarits d'une issue

Partagé par les skills `issue-*`.

Le lab n'a pas d'épic : le produit est décrit par la fiche, et une version est un milestone. Trois types d'issue, chacun avec son étiquette.

## Les règles communes

- **Les critères d'acceptation** : chacun dit une seule chose vérifiable, et comment on la vérifie (un test, une commande ou une observation). L'artisan valide chaque critère un par un. Un critère retiré est barré, jamais effacé ni renuméroté.
- **« Ce qu'on ne fait pas »** n'est jamais vide. Il nomme au moins la tentation la plus proche, celle qu'un agent zélé ajouterait de lui-même (pour un bouton d'appel : pas d'historique des appels, pas de SMS). Seule exception : l'artisan dit lui-même qu'il n'y en a aucune, et la section le note avec ses mots.
- **Les questions ouvertes** portent chacune la marque posée par l'artisan : bloquante ou peut attendre.
- **Les liens** vers le module, le journal produit, les ADR et les maquettes se font par leur chemin dans le dépôt (voir [dossier-produit.md](dossier-produit.md)).

## Une capture (à la création)

`issue-create` n'écrit que le minimum : le type, un titre, le pourquoi en deux phrases, la source, ce qu'on sait déjà. Les sections complètes viennent avec `issue-refine`.

## Une story (étiquette `story`)

- un titre qui dit le geste de l'utilisatrice ;
- **Pourquoi et pour qui**, en deux phrases ;
- **Critères d'acceptation** ;
- **Ce qu'on ne fait pas** ;
- **Maquette**, si la story touche un écran : le chemin de l'écran ;
- **Droits et rôles**, si la story touche une API ;
- **Décisions** : les décisions produit et les ADR qui s'appliquent, par leur numéro et leur effet en une ligne ; les « ADR à revoir au design », avec leur raison ;
- **Questions ouvertes**, en dernier, marquées ;
- **Liens** : la fiche, la version (milestone) s'il y en a une, les issues liées.

Questions utiles : ce que voit l'utilisatrice, le cas limite oublié, comment on saura que c'est fini.

## Un bug (étiquette `bug`)

- un titre qui dit ce qui ne marche pas, du point de vue de l'utilisatrice ;
- **Bloquant** ou non, déclaré par l'artisan à la capture ;
- **Ce qui se passe**, et **ce qui aurait dû se passer** ;
- **Impact** : qui est touché, depuis quand, à quel point ; et les occurrences, datées ;
- **Pour reproduire** : les étapes, avec des données inventées ;
- **Indices** : l'extrait utile du log, nettoyé (voir [donnees.md](donnees.md)) ;
- **Critères d'acceptation**, dont au moins un test qui échoue avant la correction ;
- **Ce qu'on ne fait pas** ;
- **Ce que ça nous apprend**, rempli en fin de dialogue : la story qui a laissé passer ce cas et le critère qui manquait ; la règle de la fiche ou du journal qui manquait (alors `product-specify`) ; la question que l'avocat du diable aurait dû poser, qui devient une remarque pour la skill.

Questions utiles : l'impact, comment reproduire, ce qui aurait dû se passer, le test qui dira que c'est corrigé.

**Un bug bloquant suit un chemin court** : `issue-refine` ne pose que ces quatre questions ; `issue-ready` ne vérifie que ces quatre points ; le reste (la cause profonde, les cas voisins, « Ce que ça nous apprend ») part dans une issue de suite, créée en même temps.

## Une idée (étiquette `idea`)

Une note trop floue pour être un besoin : un titre, la note telle que l'artisan l'a dite, et la question qui manque pour en faire un besoin. Jamais de ready, ni de version. Elle devient une story par `issue-refine` si elle tient dans un geste, ou passe par `product-specify` si elle change le produit. Les idées sont triées à chaque revue de version : story, produit, ou fermée comme « not planned », avec la raison.

## Écrire sur GitHub

- Les issues s'écrivent avec `gh`. Une étiquette ou un milestone qui manque se crée avec l'issue, et sa création fait partie de l'aperçu.
- Chaque modification d'une issue existante laisse un commentaire d'une ligne : ce qui a changé, et pourquoi.
