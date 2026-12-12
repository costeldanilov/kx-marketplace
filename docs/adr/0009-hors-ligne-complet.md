# 0009. L'application marche hors ligne dès le lot 1, et la dernière modification gagne

- **Date** : 2026-12-07
- **Statut** : accepté
- **Portée** : D'AnyLovCoiffure
- **Proposé par** : Claude (claude-opus-5-5) pendant le design technique (#17, PR #28)
- **Décidé par** : l'artisan, le 2026-12-07 ; confirmé le 2026-12-09

## Contexte

Chez la coiffeuse, le réseau manque rarement. Mais le lab veut cet exercice : une application qui marche pareil avec ou sans réseau, sur deux appareils qui doivent montrer les mêmes fiches.

## Décision

- Les écrans lisent et écrivent dans une base locale, jamais directement dans l'API.
- La base locale est IndexedDB : native dans le navigateur, rien à charger, et accessible depuis le service worker, qui reçoit les contacts partagés (ADR 0008). La recherche se fait en mémoire, sur du texte normalisé.
- Chaque modification entre dans une file d'attente, avec un identifiant d'opération : un renvoi ne crée pas de doublon.
- Au retour du réseau, la file part vers l'API dans l'ordre. Puis l'appareil demande les changements faits ailleurs depuis son dernier passage, suppressions comprises.
- **Conflit : la dernière modification gagne.** L'appareil envoie la version qu'il connaît. Si elle a changé sur le serveur, l'API applique quand même la modification et le signale. L'application affiche alors « Cette fiche a été modifiée sur l'autre appareil ».
- Une fiche est créée hors ligne avec un identifiant (GUID) produit par l'appareil.
- La protection de la base locale est décrite dans l'ADR 0010.

## Options écartées

- **Rien sur l'appareil** : rien à chiffrer ni à synchroniser, mais inutilisable sans réseau.
- **Une copie locale en lecture seule** : plus simple, mais elle perd la file d'attente et les conflits, le cœur de l'exercice.
- **SQLite en WebAssembly, sur OPFS** (le stockage de fichiers privé du site) : du vrai SQL, proche du serveur. Mais environ 1 Mo de WebAssembly à charger, un worker dédié pour OPFS, et une couche de plus à maintenir, pour quelques centaines de fiches dans une seule table.
- **SQLite natif d'Android** : une PWA n'y a pas accès ; il faudrait Capacitor, écarté (ADR 0008).
- **localStorage** : quelques Mo, du texte seulement, et il bloque l'écran à chaque lecture.

## Conséquences

- Une couche de synchronisation est à construire et à tester, dès le lot 1.
- Une modification faite sur l'autre appareil peut être écrasée. La coiffeuse en est prévenue, mais l'ancienne valeur est perdue.
- Deux créations hors ligne de la même cliente : l'API refuse la seconde, et l'appareil ouvre la fiche existante.
- Des données personnelles restent sur l'appareil : leur protection est traitée dans l'ADR 0010.
- IndexedDB n'a pas de SQL. Si le lot 2 (rendez-vous, prestations, historique) demande des requêtes relationnelles hors ligne, SQLite en WebAssembly est à reconsidérer, par un nouvel ADR.
- La synchronisation réveille la base : elle doit regrouper ses appels (ADR 0007).
