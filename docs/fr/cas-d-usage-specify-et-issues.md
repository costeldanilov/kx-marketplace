# Cas d'usage des skills `specify` et `issue-*`

Les situations du travail de tous les jours, pour essayer les skills du lab : dans quel ordre on les appelle, comment on y revient quand on en sait plus, et ce qu'on vérifie. Chaque cas se joue sur D'AnyLovCoiffure, avec des données inventées.

`issue-start` n'existe pas encore : il viendra avec l'épisode 3. Les cas qui le touchent disent ce qu'on attend de lui.

## Un geste par responsabilité

| Geste | Part de | Fait |
| --- | --- | --- |
| `specify` | Un objectif, une fiche, une spec | Écrit ou retravaille la spec. Ne crée aucune issue |
| `issue-create` | Une spec, un log, une note | Crée une issue : épic, story ou bug |
| `issue-update #n` | Une issue et une information nouvelle | Revient sur l'issue, révise ses critères ; retire `ready` si les critères changent |
| `issue-split #n` | Une épic, ou une story trop grosse | Découpe ; pour une story, l'artisan choisit de garder ou de fermer l'origine |
| `issue-ready #n` | Une story ou un bug | Contrôle, puis pose `ready` sur le « oui » de l'artisan |
| `issue-start #n` *(épisode 3)* | Une issue ready | Lance le code |

```text
besoin nouveau :  specify ─► issue-create (épic) ─► issue-split #épic ─► issue-ready #story ─► issue-start
incident       :  issue-create (bug) ─► issue-ready ─► issue-start
on en sait plus:  specify (si le besoin change) ─► issue-update, issue par issue
```

## Le parcours de base

| N° | Situation réelle | Gestes, dans l'ordre | Ce qu'on vérifie |
| --- | --- | --- | --- |
| 1 | Un besoin nouveau et large : « l'application de suivi des clientes » | `specify` avec la fiche → `issue-create` avec la spec (épic) → `issue-split #épic`, une story à la fois | La spec est enregistrée sans issue. `issue-split` ne propose que les stories du lot en cours. Chaque story renvoie à la spec et à l'épic, sans les recopier |
| 2 | Un besoin petit, un seul geste : « ajouter un bouton pour appeler la cliente » | `issue-create` avec la note → story | La skill dit qu'une spec n'est pas nécessaire. Pas d'épic |
| 3 | Un incident en production, depuis un log : la recherche plante sur un nom avec une apostrophe | `issue-create` avec le log → bug | Aucune donnée personnelle ni secret du log dans l'issue. Étapes pour reproduire avec des données inventées. Un critère est un test qui échoue avant la correction |
| 4 | Une idée notée au téléphone, dans claude.ai, sans dépôt | `specify` dans claude.ai → spec gardée dans la conversation ou le projet → plus tard, dans Claude Code, `issue-create` avec le fichier de la spec | `specify` ne touche à aucune issue. La spec se reprend telle quelle dans le dépôt |
| 5 | Le lot suivant, une fois le lot 1 livré | `issue-split #épic` | La skill trouve le lot en cours dans l'épic. Elle ne propose pas toutes les stories d'un coup |
| 6 | Une issue au titre proche existe déjà | `issue-create` avec la source | La skill montre le doublon et propose `issue-update` au lieu d'en créer une autre |
| 7 | Une note trop floue pour une issue : « il faudrait gérer les produits » | `issue-create` avec la note → la skill propose `specify` d'abord | Rien n'est créé tant que le besoin n'est pas compris |
| 8 | On donne un numéro à `issue-create` | `issue-create #19` | La skill ne crée rien et propose `issue-update`, `issue-split` ou `issue-ready` |

## Revenir quand on en sait plus

| N° | Situation réelle | Gestes, dans l'ordre | Ce qu'on vérifie |
| --- | --- | --- | --- |
| 9 | L'utilisatrice valide les maquettes, avec deux corrections | `specify` (retravailler la spec) → `issue-update #story` pour chaque story touchée | La spec change d'abord, les issues ensuite. Chaque issue reçoit un commentaire qui dit ce qui a changé, et pourquoi |
| 10 | Un besoin nouveau en plein découpage : « je la veux aussi sur ma tablette » | `specify` (retravailler la spec) → `issue-update #épic` → `issue-split #épic` pour reprendre le découpage | `specify` dit quelles issues sont touchées. Rien de ce qui était écrit ne disparaît sans que l'artisan l'ait vu |
| 11 | Une question ouverte est tranchée : la durée de conservation sera de trois ans | `issue-update #story` avec la réponse | La question sort des « Questions ouvertes » et devient un critère ou une décision |
| 12 | Une décision qui contredit un ADR accepté | `specify` ou `issue-update` → « ADR à proposer » dans les questions ouvertes | La skill n'écrit pas l'ADR. `issue-ready` refuse tant que l'ADR attend |

## Changer les critères après une découverte tardive

| N° | Situation réelle | Gestes, dans l'ordre | Ce qu'on vérifie |
| --- | --- | --- | --- |
| 13 | Pendant le code, un critère se révèle impossible à vérifier : « la recherche répond en moins d'une seconde » sans jeu de données | `issue-update #story` → `issue-ready #story` | `ready` est retiré pendant la révision. L'artisan valide le critère réécrit. Un commentaire dit la découverte et sa raison |
| 14 | Pendant le code, un cas oublié apparaît : deux clientes avec le même numéro | `issue-update #story` : un critère ajouté, si le cas tient dans la story → `issue-ready #story` | Le critère ajouté est validé un par un. L'issue repasse en ready sur décision de l'artisan |
| 15 | Pendant le code, la story se révèle trop grosse : la fusion de deux fiches s'invite | `issue-split #story` | La skill propose les deux voies, garder l'historique ou fermer et remplacer, et dit ce que chacune casse. Aucun critère d'origine n'est perdu. `ready` est retiré, chaque story repasse par `issue-ready` |
| 16 | Une découverte qui change le besoin lui-même | `specify` (retravailler la spec) → `issue-update #story` | `issue-update` le dit et renvoie à `specify` avant de toucher aux critères |

## Passer en ready, puis démarrer

| N° | Situation réelle | Gestes, dans l'ordre | Ce qu'on vérifie |
| --- | --- | --- | --- |
| 17 | Une story complète, prête pour le code | `issue-ready #story` → contrôle → « oui » de l'artisan | La skill ne pose jamais l'étiquette sans le « oui ». Un commentaire dit « Ready, sur décision de l'artisan » |
| 18 | Une story à qui il manque quelque chose : pas de « Ce qu'on ne fait pas » | `issue-ready #story` | La skill dit ce qui manque, ne pose rien, et propose `issue-update` |
| 19 | Une épic qu'on voudrait passer en ready | `issue-ready #épic` | Refus : ce sont les stories qui passent en ready. Proposition de `issue-split` |
| 20 | Démarrer une story ready *(épisode 3)* | `issue-start #story` | Attendu : il lit l'issue, crée la branche et rappelle les critères. Aucun code avant |
| 21 | Démarrer une story qui n'est pas ready *(épisode 3)* | `issue-start #story` | Attendu : refus, avec la proposition de `issue-ready` |
| 22 | Démarrer une épic *(épisode 3)* | `issue-start #épic` | Attendu : refus, avec la proposition de démarrer une de ses stories ready |

## Comment jouer un cas

1. Dans une session neuve de Claude Code, ouverte sur un clone du lab, sans autre contexte que le dépôt.
2. Lancer les skills comme dans la colonne « Gestes », avec la source du cas.
3. Répondre aux questions comme le ferait l'artisan.
4. Noter, pour chaque ligne de « Ce qu'on vérifie », si c'est tenu ou non. Un écart devient une remarque sur la skill, et le tour suivant de la boucle.
