# Rapport de session — product-specify sur D'AnyLovCoiffure

> Le rapport de l'agent, rendu à l'artisan en fin de session. Une matière brute pour le carnet, pas un épisode.
> Données du lab inventées.

Session cloud du 2026-12-13, dépôt `costeldanilov/kx-marketplace`.
Résultat : la PR #33, fusionnée, qui crée le [dossier du produit](../../../danylov-coiffure/docs/produit/README.md) ; puis deux retouches, dans la PR qui porte ce rapport.

## Le fait marquant

La commande `/kx-lab:product-specify` n'a jamais tourné : le plugin ne se charge pas en session cloud. Avec l'accord de l'artisan, la skill a été suivie à la main, depuis `plugins/kx-lab/skills/product-specify/` et ses huit références.

## Les questions posées, dans l'ordre

1. La commande n'a pas tourné : suivre la skill à la main, ou téléverser d'abord le plugin ? → à la main.
2. Google Drive sort-il entièrement du produit ? → oui.
3. Le verrou reste-t-il une règle du produit, avec le chiffrement corrigé selon l'ADR 0010 ? → oui.
4. Les versions suivent-elles l'ordre des lots, V1 et V2 montrées sur des clientes inventées ? → oui.
5. L'agenda devient-il V4, et le reste « plus tard », sans numéro ? → oui.
6. Une fiche porte-t-elle prénom, nom, numéro et adresse, sans e-mail ? → oui, après l'objection de l'artisan sur les mails.
7. Les cinq règles RGPD, avec trois ans à vérifier et quelques jours dans les sauvegardes ? → oui.
8. Deux modules, et le verrou dans la vue du ciel ? → oui.
9. Déplacer les maquettes, retirer « dernière sauvegarde », lister les quatre autres écarts ? → oui.
10. Les neuf marques des questions ouvertes ? → confirmées.
11. « Produits à éviter », la consigne, l'avertissement sans blocage ? → oui.
12. Écrire le dossier tel quel, avec les suites dans le reste du dépôt ? → oui.
13. Commiter, et pousser ? → oui.
14. Ouvrir la PR ? La surveiller ? → oui, deux fois.
15. Corriger « retrouve tout » après la remarque de Copilot ? → oui, puis la D16 à la demande de l'artisan.

## Ce que l'agent a trouvé seul dans les sources

Contradictions :

- #17 et la fiche gardent tout chez la coiffeuse, par Google Drive ; les ADR 0006, 0007 et 0009 décident un serveur.
- #17 promet un chiffrement sur l'appareil ; l'ADR 0010 l'écarte.
- #17 donne le verrou comme acquis ; l'ADR 0013 n'est que proposé.
- La fiche met l'agenda dans la première version ; #17 et le design le repoussent.
- #17 dit « nom et téléphone » ; #20 et le design disent prénom, nom, numéro, adresse.
- Les maquettes et les stories #19 à #21 divergent sur cinq points.
- Une version est « ce que l'utilisatrice peut utiliser » ; l'ADR 0012 interdit l'usage réel avant le verrou.
- #20 à #22 renvoient l'échange entre appareils au lot 3 ; l'ADR 0009 le fait dès le lot 1. Trouvée tard, à l'aperçu.

Manques :

- Pas de journal des décisions ; deux décisions de #17 sans raison écrite.
- Le sort d'une fiche supprimée dans les sauvegardes du serveur.
- La durée de conservation, jamais fixée.
- Le hors-ligne, décidé mais absent de la fiche et de #17.
- Aucune marque sur les questions ouvertes ; aucun milestone.
- Le design system : #17 nomme ses couleurs en une ligne ; les valeurs précises ne vivent que dans le CSS des maquettes.

## Ce que l'agent n'a pas trouvé, et qu'un autre a trouvé

- « Retrouve tout » promettait trop après la perte d'un appareil. C'est la relecture de Copilot qui l'a vu.
- L'agent a recopié dans le journal des décisions un fait rapporté par l'artisan pendant le dialogue, au lieu de le reformuler en besoin. C'est l'artisan qui l'a vu. Erreur de l'agent : la règle « données inventées » et `donnees.md` l'interdisaient.
- La vue du ciel parlait à la première personne. C'est l'artisan qui l'a vu.

## Ce qui a manqué ou gêné dans la skill

- La suivre à la main : rien ne garantit que toutes les références sont lues, ni qu'aucune étape n'est sautée.
- Aucun cas « réorganiser un produit qui existe déjà » : mélange de « Écrire » et « Amender ».
- Rien sur une contradiction entre deux sources, hors « un ADR accepté tranche ».
- Rien sur ce que l'artisan dit pendant le dialogue : `donnees.md` traite les logs et les sources, pas un retour oral qui porte une donnée réelle.
- Pas de gabarit pour le dossier : colonnes du journal, sections d'un `spec.md`, place des questions ouvertes.
- Marquer neuf questions d'un coup contredit « une seule question à la fois ».
- Les décisions héritées n'ont ni date ni raison ; la skill en exige.
- L'enquête en ligne n'avait pas de sens ici ; les trois ans de la CNIL restent non vérifiés.
- Le mot « lot » reste dans des ADR qu'on ne réécrit pas ; rien ne dit comment faire le pont.

## Ce que l'agent changerait dans la skill, en trois points

1. Un troisième chemin, « Reprendre un produit existant » : lister les sources, dire les contradictions avant toute question, laisser l'artisan trancher, puis ranger.
2. Une règle dans `donnees.md` sur ce que dit l'artisan : un retour réel se reformule en besoin avant d'entrer dans un fichier, et un contrôle « aucun fait réel, aucune première personne » précède l'aperçu.
3. Un gabarit du dossier : les colonnes du journal, les sections d'un `spec.md`, la place des questions ouvertes, et la façon de reprendre une décision héritée.

## Les fichiers de la PR #33

- Créés dans `danylov-coiffure/docs/produit/` : `README.md`, `vue-du-ciel.md`, `journal-des-decisions.md`, `modules/fiches-clientes/spec.md`, `modules/rendez-vous/spec.md`.
- Déplacées vers `produit/artefacts/maquettes/` : les trois maquettes ; « dernière sauvegarde » retirée de deux d'entre elles.
- Supprimé : `danylov-coiffure/docs/fiche-produit.md`.
- Modifiés : `CLAUDE.md`, `README.md`, `docs/fr/lab.md`, `danylov-coiffure/docs/design-technique.md`.

## Le plugin en session cloud

- Cause : une session cloud n'ajoute pas les marketplaces déclarés dans `.claude/settings.json` d'un dépôt, faute de fenêtre de confiance. Le plugin est activé, jamais installé.
- La documentation ne décrit aucun moyen pour un dépôt seul de charger son plugin en session cloud.
- Proposé, non appliqué : un environnement cloud dédié, avec un script de préparation qui ajoute le marketplace et installe `kx-lab` ; un ADR proposé qui complète l'ADR 0004 ; une section dans `docs/fr/preparer-son-environnement.md`. À essayer avant d'écrire l'ADR.
- Repli prouvé : téléverser `kx-lab` dans « My Uploads » sur claude.ai.

## Ce qui reste ouvert en fin de session

- Les issues #17, #19 à #22 et #30, et les milestones V1 à V4 : travail des skills `issue-*`.
- Le chargement du plugin en session cloud : une PR à part, après un essai.
