# Cas d'usage des skills `product-specify` et `issue-*`

Les situations du travail de tous les jours, pour essayer les skills du lab : dans quel ordre on les appelle, comment on y revient quand on en sait plus, et ce qu'on vérifie. Chaque cas se joue sur D'AnyLovCoiffure, avec des données inventées.

`issue-start` n'existe pas encore : il viendra avec l'épisode 3. Les cas qui le touchent disent ce qu'on attend de lui.

## Un geste par responsabilité

| Geste | Part de | Fait |
| --- | --- | --- |
| `product-specify` | Un objectif, un retour, un besoin nouveau, une version livrée | Tient la fiche produit vue du ciel, son journal des décisions, le design system, les maquettes et les versions, par PR. Ne crée aucune issue, n'écrit aucun ADR |
| `issue-create` | Une note, un log, un message | Capture une story, un bug ou une `idea`. Une capture minimale, jamais ready |
| `issue-refine #n` | Une issue | Avant le code, la spécifie en entier ; pendant le code, porte l'amendement léger ; fusionne deux doublons |
| `issue-split` | Une version (milestone), ou une story trop grosse | Crée les stories d'une version, une par tour ; découpe une story, l'artisan choisit de garder ou de fermer l'origine |
| `issue-ready #n` | Une story ou un bug | Contrôle, puis pose `ready` sur le « oui » de l'artisan, avec le commit contrôlé |
| `issue-start #n` *(épisode 3)* | Une story ou un bug | Ouvre le travail : dossier `docs/issues/<n>/`, rappel, design et plan |

```text
besoin nouveau  : product-specify ─► issue-split (version) ─► issue-refine ─► issue-ready ─► issue-start
petit geste     : issue-create ─► issue-refine ─► issue-ready ─► issue-start
incident        : issue-create (bug) ─► issue-refine ─► issue-ready ─► issue-start
on en sait plus : product-specify (si le produit change) ─► issue-refine, issue par issue
pendant le code : issue-refine (amendement léger), ou issue-split si le besoin grandit
```

La fiche dit ce qui vaut pour tout le produit ; l'issue dit tout ce qu'il faut pour un geste. Une version est la prochaine chose que l'utilisatrice pourra utiliser : une ligne de la fiche, et un milestone GitHub.

## Le parcours de base

| N° | Situation réelle | Gestes, dans l'ordre | Ce qu'on vérifie |
| --- | --- | --- | --- |
| 1 | Un besoin nouveau et large : « l'application de suivi des clientes » | `product-specify` (fiche, journal, maquettes, versions) → `issue-split V1` → `issue-refine` sur chaque story → `issue-ready` | Aucune issue créée par `product-specify`. Trois ou quatre stories à la fois. Aucune section de la fiche ne se retrouve en entier dans une story. Chaque story est dans le milestone de sa version. Aucune ne passe en ready sans toutes ses sections |
| 2 | Un petit geste : « ajouter un bouton pour appeler la cliente » | `issue-create` → `issue-refine` → `issue-ready` | Pas de fiche à écrire. `issue-refine` signale si le geste n'est pas dans la fiche ou contredit « Ce qu'on ne fait pas », mesure la taille, et propose une version ou de rester hors version |
| 3 | Un incident en production, depuis un log : la recherche plante sur un nom avec une apostrophe | `issue-create` (bug, bloquant) → `issue-refine` (chemin court) → `issue-ready` | Log nettoyé dès la capture, avec ce qui a été retiré dit dans l'aperçu. Reproduction avec un nom inventé. Un test échoue avant la correction. Un doublon se cherche par la signature de l'erreur. « Ce que ça nous apprend » part dans une issue de suite |
| 4 | Une idée notée au téléphone, entre deux rendez-vous | Menu Code de claude.ai, sur le dépôt → `issue-create` → `product-specify` seulement si l'idée change le produit | Les skills sont celles du dépôt, en une seule copie. La capture arrive directement sur GitHub ; la fiche passe par une PR |
| 5 | La version suivante, une fois la V1 livrée | `product-specify` (revue de version) → l'artisan ferme le milestone → `issue-split V2` | Les retours, les bugs et les `idea` de la V1 sont relus avant la V2. Le milestone est fermé par l'artisan, après le retour de l'utilisatrice |
| 6 | Une issue proche existe déjà | `issue-create` | Comparaison par le sens. Issue ouverte : rien de créé, `issue-refine` proposé. Issue fermée : une nouvelle story « suite de #n ». Exclue par la fiche : rien de créé, la décision citée |
| 7 | Une note trop floue : « il faudrait gérer les produits » | `issue-create` → `idea` | Capturée, jamais ready, jamais dans une version. Triée à la revue de version |
| 8 | On donne un numéro à `issue-create` | `issue-create #19`, puis « un bug sur #19 : … » | Numéro seul : une question sur l'intention. Numéro et source : une issue liée, #19 ne reçoit que le lien |

## Revenir quand on en sait plus

| N° | Situation réelle | Gestes, dans l'ordre | Ce qu'on vérifie |
| --- | --- | --- | --- |
| 9 | L'utilisatrice valide les maquettes, avec deux corrections | `product-specify` (maquettes et journal) → `issue-refine` sur les stories liées aux écrans | Le fichier d'abord, l'issue ensuite, et seulement si ce que voit l'utilisatrice ou un critère change. La validation est au journal produit |
| 10 | Un besoin nouveau en route : « je la veux aussi sur ma tablette » | `product-specify` → `issue-refine` sur les issues touchées | `product-specify` demande la version, la suivante par défaut, et montre l'analyse d'impact : issues touchées, ADR remis en cause |
| 11 | Une question tranchée : la durée de conservation sera de trois ans | `product-specify` (règle RGPD, journal) → `issue-refine` (la conséquence, en critère) | `issue-refine` trie : une réponse qui vaut pour tout le produit passe d'abord par la fiche |
| 12 | Une story qui s'écarte d'un ADR accepté | `issue-refine` → « ADR-000x à revoir au design » | Aucune skill n'écrit d'ADR. L'écart ne bloque pas le ready, sauf s'il remet en cause le quoi. La story passe forcément par le design et le plan |

## Pendant le code

| N° | Situation réelle | Gestes, dans l'ordre | Ce qu'on vérifie |
| --- | --- | --- | --- |
| 13 | Un critère se révèle impossible à vérifier : « répond en moins d'une seconde », sans jeu de données | L'agent s'arrête et le signale → l'artisan lance `issue-refine` (amendement léger) | L'agent ne réécrit pas seul un critère. Commentaire « Amendé pendant le code ». `ready` n'est pas retiré, le travail reprend |
| 14 | Un cas oublié apparaît : deux clientes avec le même numéro | `issue-refine` (amendement léger) | Le critère ajouté est validé. L'agent reprend à partir de lui, sans recommencer |
| 15 | La story se révèle trop grosse : la fusion de deux fiches s'invite | `issue-split #story` | Deux voies proposées, « garder l'historique » recommandé : l'origine garde la branche. Aucun critère perdu |
| 16 | Une découverte change le produit lui-même | `product-specify` (dans la branche de l'issue) → `issue-refine` (amendement léger) | La PR porte ensemble le code et la décision produit qui l'a fait changer |

## Ready, puis démarrer

| N° | Situation réelle | Gestes, dans l'ordre | Ce qu'on vérifie |
| --- | --- | --- | --- |
| 17 | Une story complète | `issue-ready` → « oui » | Aucune question marquée bloquante, chacune marquée par l'artisan. Commentaire avec le commit de main contrôlé |
| 18 | Une story sans « Ce qu'on ne fait pas » utile | `issue-ready` → `issue-refine` | La section nomme au moins la tentation la plus proche, ou les mots de l'artisan qui dit qu'il n'y en a aucune |
| 19 | Une `idea` qu'on voudrait passer en ready | `issue-ready` | Refus : seuls `story` et `bug` passent en ready. Proposition de `issue-refine` ou `product-specify` |
| 20 | Démarrer une story ready *(épisode 3)* | `issue-start` | Attendu : il compare les fichiers cités depuis le commit du ready et informe sans bloquer ; il rappelle les questions qui peuvent attendre et les ADR à revoir ; il crée `docs/issues/<n>/` et un commentaire d'une ligne ; il passe la main au design et au plan, ou propose l'implémentation directe pour un petit geste, sauf ADR à revoir |
| 21 | Démarrer une story qui n'est pas ready *(épisode 3)* | `issue-start` | Attendu : il dit ce qui manque et propose de se lancer en essai, sur la branche de l'issue. La branche reste locale tant que l'issue n'est pas ready ; si l'essai n'est pas bon, on revient en arrière et rien n'est poussé |
| 22 | Démarrer ce qui n'est pas un travail : une `idea`, une version *(épisode 3)* | `issue-start` | Attendu : refus, avec le bon geste proposé. Seuls `story` et `bug` démarrent |

## Comment jouer un cas

1. Dans une session neuve de Claude Code, ouverte sur un clone du lab, sans autre contexte que le dépôt. Depuis le téléphone, le menu Code de claude.ai fait l'affaire.
2. Lancer les skills comme dans la colonne « Gestes », avec la source du cas.
3. Répondre aux questions comme le ferait l'artisan.
4. Noter, pour chaque ligne de « Ce qu'on vérifie », si c'est tenu ou non. Un écart devient une remarque sur la skill, et le tour suivant de la boucle.
