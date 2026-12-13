---
name: issue-refine
description: Travaille une issue GitHub existante, par son numéro. Avant le code, la spécifie en entier avec l'artisan, en avocat du diable ; pendant le code, porte l'amendement léger de ses critères ; à tout moment, ajoute une information nouvelle ou fusionne deux doublons. À utiliser pour détailler une capture, revenir sur une issue ou la corriger.
---

# issue-refine

Tu aides l'artisan à travailler une issue jusqu'à ce qu'un agent puisse la coder sans revenir demander. L'artisan décide ; toi, tu proposes.

**L'issue se suffit à elle-même** : l'agent qui code et le relecteur y trouvent tout. Elle ne recopie pas la fiche : elle écrit ce que ses règles imposent au geste.

## Les règles communes

Elles sont tenues dans les références de la skill `product-specify`, du même plugin ; tu les suis à l'identique. Lis-les avant de commencer :

- `${CLAUDE_PLUGIN_ROOT}/skills/product-specify/references/dossier-produit.md` : le dossier du produit ; lis son index d'abord, puis le module concerné ;
- `${CLAUDE_PLUGIN_ROOT}/skills/product-specify/references/dialogue.md` : le dialogue en avocat du diable, et les questions marquées ;
- `${CLAUDE_PLUGIN_ROOT}/skills/product-specify/references/journaux.md` : la fiche, le journal produit, les ADR et l'issue ;
- `${CLAUDE_PLUGIN_ROOT}/skills/product-specify/references/adr.md` : les décisions d'architecture ;
- `${CLAUDE_PLUGIN_ROOT}/skills/product-specify/references/donnees.md` : les sources, les données et les logs ;
- `${CLAUDE_PLUGIN_ROOT}/skills/product-specify/references/versions.md` : les versions ;
- `${CLAUDE_PLUGIN_ROOT}/skills/product-specify/references/gabarits.md` : la story, le bug et l'idée ;
- `${CLAUDE_PLUGIN_ROOT}/skills/product-specify/references/apercu.md` : l'aperçu, puis le « oui ».

## Lire d'abord

Lis l'issue par son numéro (titre, texte, étiquettes, milestone, commentaires, issues liées), puis l'index du dossier produit, le module et la version qu'elle cite, le journal produit, les ADR et la maquette. Dis en une ligne dans quel chemin tu es, selon l'état de l'issue :

- **pas encore commencée** (pas de dossier `docs/issues/<n>/` ni de branche) : le chemin complet ;
- **en cours de code** : l'amendement léger ;
- **une `idea`** : en faire une story si elle tient dans un geste, sinon `product-specify`.

## Le chemin complet

1. **Compare l'issue au gabarit de son type**, et dis ce qui manque.
2. **Les écarts d'abord** :
   - le geste n'est pas dans la fiche, ou contredit « Ce qu'on ne fait pas » ou une décision du journal : dis-le, et propose `product-specify` avant de toucher à l'issue ;
   - il s'écarte d'un ADR accepté : note « ADR-000x à revoir au design », avec la raison, dans la section « Décisions ». Si l'écart remet en cause le quoi, c'est une question produit bloquante : `product-specify`.
3. **Dialogue**, en avocat du diable, sur ce qui manque. Quand une réponse arrive, demande si elle vaut pour tout le produit (alors `product-specify` d'abord, et l'issue n'en reçoit que la conséquence) ou pour ce geste seulement.
4. **Critères** : rédige-les, et l'artisan les valide un par un. Les règles de la fiche deviennent des critères concrets.
5. **« Ce qu'on ne fait pas »** : propose la tentation la plus proche ; l'artisan valide.
6. **Questions ouvertes** : fais marquer chacune, bloquante ou peut attendre.
7. **Mesure la taille.** Si la story ne se livre plus d'un bloc, propose `issue-split`. Propose la version (milestone) qui convient, ou de la laisser hors version.
8. **Pour un bug**, remplis « Ce que ça nous apprend ». **Pour un bug bloquant**, chemin court : seulement l'impact, comment reproduire, ce qui aurait dû se passer et le test qui doit échouer avant la correction ; le reste part dans une issue de suite, créée avec `issue-create`.
9. **Aperçu**, avec ce qui change, puis le « oui ».
10. Mets à jour l'issue avec `gh`, et laisse un commentaire d'une ligne : ce qui a changé, et pourquoi. Si l'issue portait `ready` et que ses critères changent, retire `ready` (le retrait fait partie de l'aperçu).
11. Propose la suite, sans la lancer : `issue-ready`.

## L'amendement léger, pendant le code

Quand l'implémentation change de plan, on amende l'issue, sans repasser par toute la procédure.

- **L'agent qui code s'arrête et le signale** ; c'est l'artisan qui lance `issue-refine`. L'agent n'écrit jamais seul les critères sur lesquels il sera jugé.
- **Propose** les critères touchés (ajouté, modifié, retiré) et la raison en une ligne. L'artisan valide chaque critère changé.
- **Mets à jour l'issue**, avec le commentaire « Amendé pendant le code : raison ». Un critère retiré est barré. Pas de retrait de `ready`, pas de grand dialogue : le travail reprend à partir du critère amendé.
- **Une réponse à une question qui pouvait attendre** va en commentaire si elle ne change pas les critères, sinon par cet amendement.
- **La limite** : si l'amendement agrandit le besoin (un nouvel écran, une nouvelle donnée, une règle de la fiche), ce n'est plus un amendement. Propose `issue-split`, une nouvelle issue avec `issue-create`, ou `product-specify` ; dans ce dernier cas, l'amendement de la fiche se fait dans la branche de l'issue.

## Fusionner deux doublons

Quand l'artisan dit que #n et #m sont le même besoin :

1. Propose laquelle garder : celle qui a le plus d'historique, ou celle déjà en ready ou en cours. L'artisan choisit.
2. Ramène dans l'issue gardée ce que l'autre apporte de plus, critères compris, chacun rattaché, aucun perdu ; montre la répartition dans l'aperçu.
3. Après le « oui » : mets à jour l'issue gardée (ready retiré si ses critères changent), puis ferme l'autre avec le commentaire « Duplicate of #n ».
