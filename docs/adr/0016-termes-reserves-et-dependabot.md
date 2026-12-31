# 0016. Les termes réservés sont bloqués en CI, et Dependabot ne reçoit pas leur liste

- **Date** : 2026-12-31
- **Statut** : accepté
- **Portée** : lab
- **Proposé par** : Claude, pendant la revue de la PR #36, à la demande de l'artisan
- **Décidé par** : l'artisan, le 2026-12-31
- **Remplace** : l'[ADR 0002](0002-termes-reserves-en-ci.md)

## Contexte

L'ADR 0002 bloque en CI les termes réservés à l'atelier privé. La liste est un secret Actions, et le contrôle échoue sans elle. Depuis la PR #36, Dependabot propose des PR qui montent les actions du workflow. GitHub ne donne pas les secrets d'Actions à ces PR : le contrôle y échouerait toujours. Leur donner le secret serait pire : une PR de Dependabot fait tourner une nouvelle version d'action, et une action compromise peut lire les secrets du job.

## Décision

- Le workflow `validate` échoue si un fichier modifié par la PR contient un terme réservé, sans tenir compte de la casse.
- La liste vient d'un secret Actions du dépôt (`RESERVED_TERMS`, un terme par ligne). Elle n'est jamais versionnée, et jamais donnée à Dependabot.
- Le message d'échec donne le fichier et la ligne, jamais le terme.
- Le contrôle échoue s'il ne peut pas travailler : secret absent ou vide, erreur de `git diff` ou de `grep`.
- **Une PR dont l'auteur est `dependabot[bot]`** ne lit pas le secret. À la place, le workflow vérifie qu'elle ne modifie que des fichiers sous `.github/workflows/`. Tout autre chemin, une liste de fichiers vide ou illisible font échouer le contrôle.
- L'auteur est celui de la PR, pas celui du dernier push : une PR de Dependabot reste traitée comme telle si quelqu'un d'autre y pousse.
- Pour toute autre PR et pour le push sur `main`, rien ne change.

## Options écartées

- **Une liste versionnée dans le dépôt** : la publier divulguerait ce qu'elle protège.
- **Réécrire l'historique pour effacer la fuite passée** : le dépôt avait déjà été cloné, et le diff de la PR #3 reste visible. La fuite est acceptée comme antériorité publique datée.
- **Lire tout l'historique à chaque PR** : seuls les fichiers modifiés par la PR sont lus.
- **Donner le secret à Dependabot** (secret Dependabot du même nom) : la liste serait à la portée d'une action compromise.
- **Sauter le contrôle pour Dependabot, sans rien vérifier** : une PR de Dependabot pourrait alors toucher n'importe quel fichier sans être lue.
- **Reconnaître Dependabot par `github.actor`** : c'est l'auteur du dernier push, pas celui de la PR.

## Conséquences

- Un fichier modifié est lu en entier : un terme déjà présent sur `main` refait échouer la PR qui touche ce fichier. C'est arrivé sur la PR #27, et le secret a été ajusté.
- Les messages de commit, les issues et les commentaires ne sont pas contrôlés : la vigilance reste humaine.
- Le secret doit exister dans tout fork ou copie qui fait tourner la CI.
- Dans une PR de Dependabot, le contenu des workflows modifiés n'est pas comparé à la liste avant la fusion. Il l'est après, par le push sur `main`. La relecture humaine de ces PR compte d'autant plus.
- Si Dependabot suit un jour autre chose que les actions, ses PR échoueront : il faudra un nouvel ADR.
