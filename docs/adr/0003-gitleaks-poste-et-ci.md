# 0003. Les secrets sont arrêtés par Gitleaks, sur le poste et en CI

- **Date** : 2026-12-07
- **Statut** : accepté
- **Portée** : lab
- **Proposé par** : Claude (claude-opus-5-5) pendant la story #24 ; consigné le 2026-12-08, d'après les commits `7ddc7ff`, `f67e9a8` et `f51f517`
- **Décidé par** : l'artisan, le 2026-12-07 ; confirmé le 2026-12-08

## Contexte

Un secret poussé reste dans l'historique : il faut le révoquer, et le retirer demande de réécrire l'historique. Le dépôt est public. GitHub y fait déjà tourner le secret scanning avec la protection au push, mais seulement pour les secrets au format connu d'un fournisseur. Les secrets génériques passent : mot de passe dans une chaîne de connexion, clé privée collée.

## Décision

- **Sur le poste** : un hook `pre-commit` versionné dans `.githooks/` lance Gitleaks sur les changements indexés. Chaque clone l'active avec `git config core.hooksPath .githooks`. Sans Gitleaks installé, le hook refuse le commit. Les hooks sont forcés en fins de ligne LF.
- **En CI** : le workflow `validate` analyse tout l'historique, avec l'image officielle `ghcr.io/gitleaks/gitleaks:v8.30.1` épinglée par son empreinte. L'étape échoue si git ne peut pas lire le dépôt.

## Options écartées

- **Le poste seul, en comptant sur GitHub et sur la revue Copilot** : un commit fait avec `--no-verify`, ou depuis un poste sans le hook, laisserait passer un secret générique. Copilot relit sans garantie, et après le push.
- **Le framework `pre-commit`** : il demande Python, absent du poste.
- **Husky ou Lefthook** : ils demandent un `package.json` à la racine.
- **Le binaire téléchargé par `curl`, avec sa somme de contrôle** : même garantie que l'image, mais neuf lignes au lieu de quatre. Remplacé le jour même.
- **L'action `gitleaks/gitleaks-action`** : sa propre licence, sa propre version de Gitleaks, et un jeton GitHub.

## Conséquences

- Un secret est arrêté au commit sur un poste équipé, et au plus tard dans la PR.
- Chaque clone doit installer Gitleaks et activer le hook : le guide [Préparer son environnement](../fr/preparer-son-environnement.md) le dit.
- Dans le conteneur, git refusait le dépôt monté, et Gitleaks passait au vert sans rien analyser. D'où le `git rev-parse` avant l'analyse : vérifier que l'outil a vraiment travaillé fait partie de la décision.
- Changer de version demande de changer l'étiquette et l'empreinte ensemble.
