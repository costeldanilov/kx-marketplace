# 0002. Les termes réservés à l'atelier privé sont bloqués en CI

- **Date** : 2026-12-06
- **Statut** : remplacé par [0016](0016-termes-reserves-et-dependabot.md)
- **Portée** : lab
- **Proposé par** : Claude (claude-opus-5-5), consigné après coup le 2026-12-08, d'après l'issue #25 et les commits `516da41` et `89fb656`
- **Décidé par** : l'artisan, le 2026-12-06 (issue #25) ; confirmé le 2026-12-08

## Contexte

Le lab est public, l'atelier est privé ([ADR 0001](0001-depot-public-lab.md)). Une ancienne spécification publiée dans le lab a déjà exposé des éléments de conception internes. Il faut qu'une PR qui ajoute un terme réservé soit bloquée avant la fusion, sans que la liste de ces termes devienne elle-même publique.

## Décision

- Le workflow `validate` échoue si un fichier modifié par la PR contient un terme réservé, sans tenir compte de la casse.
- La liste vient d'un secret Actions du dépôt (`RESERVED_TERMS`, un terme par ligne). Elle n'est jamais versionnée.
- Le message d'échec donne le fichier et la ligne, jamais le terme.
- Le contrôle échoue s'il ne peut pas travailler : secret absent ou vide, erreur de `git diff` ou de `grep`.

## Options écartées

- **Une liste versionnée dans le dépôt** : la publier divulguerait ce qu'elle protège.
- **Réécrire l'historique pour effacer la fuite passée** : le dépôt avait déjà été cloné, et le diff de la PR #3 reste visible. La fuite est acceptée comme antériorité publique datée.
- **Lire tout l'historique à chaque PR** : seuls les fichiers modifiés par la PR sont lus.

## Conséquences

- Un fichier modifié est lu en entier : un terme déjà présent sur `main` refait échouer la PR qui touche ce fichier. C'est arrivé sur la PR #27, et le secret a été ajusté.
- Les messages de commit, les issues et les commentaires ne sont pas contrôlés : la vigilance reste humaine.
- Le secret doit exister dans tout fork ou copie qui fait tourner la CI.
