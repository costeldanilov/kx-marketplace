# Les gabarits d'une issue

Partagé par `issue-create`, `issue-update` et `issue-split`.

## Les critères d'acceptation

- Chaque critère dit une seule chose vérifiable, et comment on la vérifie : un test, une commande ou une observation.
- **L'artisan valide chaque critère un par un.**
- Un critère dit le besoin, pas la solution.

## Une épic (étiquette `epic`)

- un titre court ;
- **Pourquoi et pour qui**, en deux phrases ;
- **Spec** : le lien vers la spec ;
- **Ce qu'on ne fait pas** : jamais vide, repris de la spec en une ligne par point ;
- **Découpage en lots** : chaque lot en une ligne, puis ses stories, d'abord sans lien, puis avec le lien de leur issue une fois créée ;
- **Questions ouvertes**, en dernier.

Questions utiles : rien, sauf ce que la spec laisse ouvert et qui bloquerait le premier lot.

## Une story (étiquette `story`)

- un titre qui dit le geste de l'utilisatrice ;
- **Pourquoi et pour qui**, en deux phrases ;
- **Critères d'acceptation** ;
- **Ce qu'on ne fait pas** : jamais vide ;
- **Maquette**, si la story touche un écran : le lien vers l'écran, ou un croquis en texte ;
- **Droits et rôles**, si la story touche une API ;
- **Décisions d'architecture**, si des ADR s'appliquent : le lien de chacun et ce qu'il impose, en une ligne ;
- **Questions ouvertes**, en dernier, s'il en reste ;
- le lien vers la spec, vers l'épic parente et vers les stories liées, s'il y en a.

Questions utiles : ce que voit l'utilisatrice, le cas limite oublié, comment on saura que c'est fini.

## Un bug (étiquette `bug`)

- un titre qui dit ce qui ne marche pas, du point de vue de l'utilisatrice ;
- **Ce qui se passe**, et **ce qui aurait dû se passer** ;
- **Impact** : qui est touché, depuis quand, à quel point ;
- **Pour reproduire** : les étapes, avec des données inventées ;
- **Indices** : l'extrait utile du log, nettoyé de toute donnée personnelle et de tout secret ;
- **Critères d'acceptation**, dont au moins un test qui échoue avant la correction ;
- **Ce qu'on ne fait pas** : jamais vide (par exemple, la cause profonde, si elle demande sa propre issue).

Questions utiles : l'impact, comment reproduire, ce qui aurait dû se passer, le critère qui dira que c'est corrigé. Si le log ne suffit pas pour reproduire, dis-le.

## Écrire sur GitHub

- Les issues s'écrivent avec `gh`. Une étiquette qui manque se crée avec l'issue, et sa création fait partie de l'aperçu.
- Chaque modification d'une issue existante laisse un commentaire d'une ligne qui dit ce qui a changé, et pourquoi.
