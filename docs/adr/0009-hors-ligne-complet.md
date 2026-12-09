# 0009. L'application marche hors ligne dès le lot 1, et la dernière modification gagne

- **Date** : 2026-12-07
- **Statut** : accepté
- **Portée** : D'AnyLovCoiffure
- **Proposé par** : Claude (claude-opus-5-5) pendant le design technique (#17, PR #28)
- **Décidé par** : l'artisan, le 2026-12-07 ; confirmé le 2026-12-09

## Contexte

Chez la coiffeuse, le réseau manque rarement. Mais le lab veut cet exercice : une application qui marche pareil avec ou sans réseau, sur deux appareils qui doivent montrer les mêmes fiches.

## Décision

- Les écrans lisent et écrivent dans une base locale (IndexedDB), jamais directement dans l'API.
- Chaque modification entre dans une file d'attente, avec un identifiant d'opération : un renvoi ne crée pas de doublon.
- Au retour du réseau, la file part vers l'API dans l'ordre. Puis l'appareil demande les changements faits ailleurs depuis son dernier passage, suppressions comprises.
- **Conflit : la dernière modification gagne.** L'appareil envoie la version qu'il connaît. Si elle a changé sur le serveur, l'API applique quand même la modification et le signale. L'application affiche alors « Cette fiche a été modifiée sur l'autre appareil ».
- Une fiche est créée hors ligne avec un identifiant (GUID) produit par l'appareil.
- La base locale est chiffrée : voir l'ADR 0010.

## Options écartées

- **Rien sur l'appareil** : rien à chiffrer ni à synchroniser, mais inutilisable sans réseau.
- **Une copie locale en lecture seule** : plus simple, mais elle perd la file d'attente et les conflits, le cœur de l'exercice.

## Conséquences

- Une couche de synchronisation est à construire et à tester, dès le lot 1.
- Une modification faite sur l'autre appareil peut être écrasée. La coiffeuse en est prévenue, mais l'ancienne valeur est perdue.
- Deux créations hors ligne de la même cliente : l'API refuse la seconde, et l'appareil ouvre la fiche existante.
- Des données personnelles restent sur l'appareil : il faut les chiffrer (ADR 0010).
- La synchronisation réveille la base : elle doit regrouper ses appels (ADR 0007).
