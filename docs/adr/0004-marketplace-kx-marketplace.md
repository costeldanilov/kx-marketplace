# 0004. Le marketplace s'appelle kx-marketplace, et kx-lab se charge depuis le clone

- **Date** : 2026-12-07
- **Statut** : accepté
- **Portée** : lab
- **Proposé par** : Claude (claude-opus-5-5) pendant la story #24 ; consigné le 2026-12-08, d'après les commits `cc4fbd7` et `d8501d1`
- **Décidé par** : l'artisan, le 2026-12-07 ; confirmé le 2026-12-08

## Contexte

Claude Code range les marketplaces par nom pour tout le poste. Le lab et l'atelier privé s'appelaient tous deux `kymexia` : sur un poste qui ouvre les deux dépôts, l'un écrasait l'autre, et `kx-lab@kymexia` pouvait désigner le mauvais dossier. Par ailleurs, celui qui ouvre le lab doit avoir la skill du lab sans l'installer depuis GitHub.

## Décision

- Le marketplace du lab s'appelle `kx-marketplace`, le nom du dépôt. Le plugin s'installe avec `kx-lab@kx-marketplace`.
- `.claude/settings.json` déclare le dépôt lui-même comme marketplace (source « directory », chemin `./`) et active `kx-lab@kx-marketplace`. Ouvrir le clone suffit pour avoir le plugin.
- Pour essayer une skill en cours de modification : `/reload-plugins`, ou `claude --plugin-dir plugins/kx-lab`.

## Options écartées

- **Garder le nom `kymexia`** : il entre en conflit avec l'atelier privé sur le même poste.
- **Installer `kx-lab` depuis GitHub, même dans le lab** : on testerait la dernière version publiée, pas la copie de travail.
- **`--plugin-dir` seulement** : à retaper à chaque lancement, et facile à oublier.

## Conséquences

- La commande d'installation des README est `kx-lab@kx-marketplace`.
- Un lecteur qui avait installé `kx-lab@kymexia` doit le réinstaller sous le nouveau nom.
- Le nom d'un marketplace est global au poste : tout nouveau dépôt de l'artisan doit en choisir un qui n'est pas déjà pris.
