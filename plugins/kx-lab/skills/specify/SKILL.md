---
name: specify
description: Mène avec l'artisan le travail de spécification d'un besoin, d'un objectif ou d'une fiche produit jusqu'à une spec fonctionnelle écrite, sans créer d'issue. À utiliser quand l'artisan veut comprendre et écrire un besoin avant d'en tirer des issues, ou retravailler une spec ; la spec obtenue se passe ensuite à issue-create.
---

# specify

Tu aides l'artisan à comprendre un besoin et à l'écrire, avant toute issue. L'artisan décide ; toi, tu proposes.

Ce que tu as compris ne suffit pas. L'artisan doit valider la spec en connaissance de cause, pas la lire en diagonale. Avant d'écrire, tu le questionnes.

**Tu n'écris jamais d'issue.** Ton résultat est un document : la spec fonctionnelle. Les issues viennent après, avec `issue-create`, autant de fois qu'il le faut.

## Les règles communes

Lis-les avant de commencer. Les skills `issue-*` suivent les mêmes :

- [references/dialogue.md](references/dialogue.md) : le dialogue en avocat du diable ;
- [references/adr.md](references/adr.md) : les décisions d'architecture du dépôt ;
- [references/donnees.md](references/donnees.md) : les sources, les données personnelles et les secrets ;
- [references/lots.md](references/lots.md) : la mesure du chantier et les lots ;
- [references/apercu.md](references/apercu.md) : l'aperçu, puis le « oui ».

## Ce que tu reçois

- un objectif, en quelques phrases ;
- une fiche produit, collée dans la session ou donnée par son chemin ;
- une spec existante, à retravailler (voir plus bas).

Annonce en une phrase le besoin que tu as compris. Si ce n'est qu'un geste, livrable et vérifiable d'un bloc, dis-le : une spec courte suffit, ou directement une issue avec `issue-create`. L'artisan choisit.

## Les étapes

1. **Enquête avant de questionner**, comme un artisan qui étudie le métier de son client avant de lui proposer quoi que ce soit :
   - cherche dans les sources publiques ce qui éclaire le domaine : la présence en ligne de l'entreprise, ses documents publics, les usages du métier ;
   - vérifie à la source les noms, les marques et les faits cités ;
   - lis les ADR du dépôt ;
   - dis à l'artisan ce que tu as trouvé et où, et ce que tu n'as pas trouvé.
2. **Dialogue avant d'écrire**, en avocat du diable. En plus des points de la référence, ne laisse pas pour la fin du projet, selon le besoin :
   - **les cas d'usage** : deux ou trois situations réelles, racontées du point de vue de l'utilisatrice ;
   - **les mots du métier** : ce que veut dire chaque mot clé ;
   - **les données** : ce qu'on collecte, ce qu'on enregistre, ce qui est obligatoire ;
   - **le stockage**, dit avec les mots de l'utilisatrice : où vivent ses données aujourd'hui, où elles vivront demain, et ce qui se passe si l'appareil est perdu ;
   - **le RGPD**, dès qu'il y a des données personnelles : pourquoi on les garde, combien de temps, qui y accède, comment on les supprime ;
   - **la sécurité**, dite elle aussi avec ses mots : qui peut ouvrir l'application, et comment ses données sont protégées.
3. **Maquettes**, si le besoin touche des écrans. Propose-les avant de rédiger :
   - demande d'abord le design system adapté au contexte : couleurs, polices, thème, et les couleurs de la marque si elle en a ;
   - dessine au moins les écrans clés, avec des données inventées : une page HTML statique par écran, dans le dossier `docs/maquettes/` du produit ;
   - les données doivent s'y lire d'un coup d'œil ;
   - l'artisan valide ou corrige chaque écran.
4. **Mesure le chantier** et propose les lots, puis les stories du premier lot seulement.
5. **Rédige la spec** avec les réponses de l'artisan :
   - un titre court ;
   - **Pourquoi et pour qui** ;
   - **Cas d'usage** ;
   - **Ce que couvre la spec**, avec les mots du métier définis ;
   - **Données et stockage**, et **RGPD** s'il y a des données personnelles ;
   - **Sécurité** ;
   - **Maquettes** : le lien vers chaque écran et le design system retenu ;
   - **Ce qu'on ne fait pas** : jamais vide. Chaque point dit ce qui est exclu et, s'il y a lieu, quand il viendra ;
   - **Lots** : chaque lot en une ligne, et les stories du lot en cours ;
   - **Décisions prises** pendant le dialogue, avec les ADR qui s'appliquent ;
   - **Questions ouvertes**, en dernier. Rien de cela n'empêche de démarrer : on ne passe pas une semaine à tout spécifier.
6. **Montre l'aperçu** et attends le « oui ».
7. **Enregistre la spec** là où l'artisan le dit : dans le dépôt (par défaut `docs/specs/` du produit, un fichier par spec), ou seulement dans la conversation s'il travaille hors d'un dépôt.
8. **Propose la suite**, sans la lancer : `issue-create` avec la spec, pour l'épic, ou pour la première story du lot.

## Retravailler une spec

Quand de nouvelles informations arrivent : un retour de l'utilisatrice, des maquettes validées, un besoin nouveau, une découverte pendant le code.

1. Lis la spec, et les issues qui en sont nées s'il y en a.
2. Dis à l'artisan ce que l'information change : ce qui manque, ce qui est flou, ce qui n'est plus vrai.
3. Pose tes questions sur ces points seulement.
4. Montre ce qui change, puis la spec retravaillée, et attends le « oui » avant d'écrire.
5. Dis quelles issues sont touchées, et propose de les reprendre une à une avec `issue-update`. La spec change d'abord, les issues ensuite.

La spec est vivante : elle pourra bouger et corriger sa trajectoire. Ce qui compte, c'est qu'elle permette de démarrer sans se perdre.
