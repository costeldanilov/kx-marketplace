# Cas d'usage de `specify` et `issue-create`

Les situations du travail de tous les jours, pour essayer les deux skills du lab : dans quel ordre on les appelle, comment on y revient quand on en sait plus, et ce qu'on vérifie. Chaque cas se joue sur D'AnyLovCoiffure, avec des données inventées.

`issue-start` n'existe pas encore : il viendra avec l'épisode 3. Les cas qui le touchent disent ce qu'on attend de lui.

## Le parcours de base

```text
objectif ou fiche ──► specify ──► spec ──► issue-create (épic)
                                             │
                                             ▼
                          issue-create (story 1 du lot), puis 2, 3…
                                             │
                                             ▼
                          issue-create #story « ready » ──► issue-start (épisode 3)
```

## La matrice

| N° | Situation réelle | Gestes, dans l'ordre | Ce qu'on vérifie |
| --- | --- | --- | --- |
| 1 | Un besoin nouveau et large : « l'application de suivi des clientes » | `specify` avec la fiche → `issue-create` avec la spec (épic) → `issue-create #épic` une fois par story du lot 1 | La spec est enregistrée sans issue. Une seule issue par passage. Chaque story renvoie à la spec et à l'épic, sans les recopier |
| 2 | Un besoin petit, un seul geste : « ajouter un bouton pour appeler la cliente » | `issue-create` avec la note → story | La skill dit qu'une spec n'est pas nécessaire. Pas d'épic |
| 3 | Un incident en production, depuis un log : la recherche plante sur un nom avec une apostrophe | `issue-create` avec le log → bug | Aucune donnée personnelle ni secret du log dans l'issue. Étapes pour reproduire avec des données inventées. Un critère est un test qui échoue avant la correction |
| 4 | Une idée notée au téléphone, dans claude.ai, sans dépôt | `specify` dans claude.ai → spec gardée dans la conversation ou le projet → plus tard, dans Claude Code, `issue-create` avec le fichier de la spec | `specify` ne touche à aucune issue. La spec se reprend telle quelle dans le dépôt |
| 5 | Le lot suivant, une fois le lot 1 livré | `issue-create #épic` → story suivante du lot 2 | La skill trouve le lot en cours dans l'épic. Elle ne propose pas toutes les stories d'un coup |
| 6 | Une issue au titre proche existe déjà | `issue-create` avec la source | La skill montre le doublon et propose de le retravailler au lieu d'en créer un autre |
| 7 | Une note trop floue pour une issue : « il faudrait gérer les produits » | `issue-create` avec la note → la skill propose `specify` d'abord | Rien n'est créé tant que le besoin n'est pas compris |

## Revenir quand on en sait plus

| N° | Situation réelle | Gestes, dans l'ordre | Ce qu'on vérifie |
| --- | --- | --- | --- |
| 8 | L'utilisatrice valide les maquettes, avec deux corrections | `specify` (retravailler la spec) → `issue-create #story` pour chaque story touchée | La spec change d'abord, les issues ensuite. Chaque issue reçoit un commentaire qui dit ce qui a changé |
| 9 | Un besoin nouveau en plein découpage : « je la veux aussi sur ma tablette » | `specify` (retravailler la spec) → `issue-create #épic` → reprise du découpage | La skill dit quelles issues sont touchées. Rien de ce qui était écrit ne disparaît sans que l'artisan l'ait vu |
| 10 | Une question ouverte est tranchée : la durée de conservation sera de trois ans | `issue-create #story` avec la réponse | La question sort des « Questions ouvertes » et devient un critère ou une décision |
| 11 | Une décision qui contredit un ADR accepté | `specify` ou `issue-create` → « ADR à proposer » dans les questions ouvertes | La skill n'écrit pas l'ADR. L'issue ne peut pas passer en ready tant que l'ADR attend |

## Changer les critères après une découverte tardive

| N° | Situation réelle | Gestes, dans l'ordre | Ce qu'on vérifie |
| --- | --- | --- | --- |
| 12 | Pendant le code, un critère se révèle impossible à vérifier : « la recherche répond en moins d'une seconde » sans jeu de données | `issue-create #story` (réviser les critères) | L'étiquette `ready` est retirée pendant la révision. L'artisan valide le critère réécrit. Un commentaire dit la découverte et sa raison |
| 13 | Pendant le code, un cas oublié apparaît : deux clientes avec le même numéro | `issue-create #story` : un critère ajouté si le cas tient dans la story | Le critère ajouté est validé un par un. L'issue repasse en ready sur décision de l'artisan |
| 14 | Pendant le code, la découverte agrandit le besoin : il faudrait fusionner deux fiches | `issue-create` → une nouvelle story, liée à la première | La story en cours garde sa taille. La nouvelle story suit le parcours normal |
| 15 | Une découverte qui change le besoin lui-même | `specify` (retravailler la spec) → `issue-create #story` | La skill le dit et renvoie à `specify` avant de toucher aux critères |

## Passer en ready, puis démarrer

| N° | Situation réelle | Gestes, dans l'ordre | Ce qu'on vérifie |
| --- | --- | --- | --- |
| 16 | Une story complète, prête pour le code | `issue-create #story` « ready » → contrôle → « oui » de l'artisan → étiquette `ready` | La skill ne pose jamais l'étiquette sans le « oui ». Un commentaire dit « Ready, sur décision de l'artisan » |
| 17 | Une story à qui il manque quelque chose : pas de « Ce qu'on ne fait pas » | `issue-create #story` « ready » | La skill dit ce qui manque et propose de le compléter. Pas d'étiquette |
| 18 | Une épic qu'on voudrait passer en ready | `issue-create #épic` « ready » | Refus : ce sont les stories qui passent en ready |
| 19 | Démarrer une story ready *(épisode 3)* | `issue-start #story` | Attendu : il lit l'issue, crée la branche et rappelle les critères. Aucun code avant |
| 20 | Démarrer une story qui n'est pas ready *(épisode 3)* | `issue-start #story` | Attendu : refus, avec la proposition de `issue-create #story` « ready » |
| 21 | Démarrer une épic *(épisode 3)* | `issue-start #épic` | Attendu : refus, avec la proposition de démarrer une de ses stories ready |

## Comment jouer un cas

1. Dans une session neuve de Claude Code, ouverte sur un clone du lab, sans autre contexte que le dépôt.
2. Lancer la skill comme dans la colonne « Gestes », avec la source du cas.
3. Répondre aux questions comme le ferait l'artisan.
4. Noter, pour chaque ligne de « Ce qu'on vérifie », si c'est tenu ou non. Un écart devient une remarque sur la skill, et le tour suivant de la boucle.
