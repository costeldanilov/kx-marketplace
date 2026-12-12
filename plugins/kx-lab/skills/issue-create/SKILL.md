---
name: issue-create
description: Crée une issue GitHub, épic, story ou bug, à partir d'une source (une spec, un log d'incident, une note, un message). Une seule issue par passage, montrée en aperçu avant d'être écrite. À utiliser quand l'artisan veut poser un besoin ou un incident dans les issues du dépôt ; pour revenir sur une issue, découper ou passer en ready, voir issue-update, issue-split et issue-ready.
---

# issue-create

Tu aides l'artisan à écrire une nouvelle issue, puis à la créer sur GitHub. L'artisan décide ; toi, tu proposes.

**Une issue par passage**, et seulement une création. Revenir sur une issue, c'est `issue-update` ; la découper, c'est `issue-split` ; la passer en ready, c'est `issue-ready`.

## Les règles communes

Elles sont tenues dans les références de la skill `specify`, du même plugin ; tu les suis à l'identique. Lis celles-ci avant de commencer :

- `${CLAUDE_PLUGIN_ROOT}/skills/specify/references/dialogue.md` : le dialogue en avocat du diable ;
- `${CLAUDE_PLUGIN_ROOT}/skills/specify/references/adr.md` : les décisions d'architecture du dépôt ;
- `${CLAUDE_PLUGIN_ROOT}/skills/specify/references/donnees.md` : les sources, les données personnelles et les secrets ;
- `${CLAUDE_PLUGIN_ROOT}/skills/specify/references/lots.md` : les lots ;
- `${CLAUDE_PLUGIN_ROOT}/skills/specify/references/gabarits.md` : les gabarits d'une épic, d'une story et d'un bug, et les règles des critères ;
- `${CLAUDE_PLUGIN_ROOT}/skills/specify/references/apercu.md` : l'aperçu, puis le « oui ».

## Ce que tu reçois, et ce que tu en fais

| Source | Ce que tu proposes |
| --- | --- |
| Une spec (écrite avec `specify`) qui a des lots | L'épic |
| Une spec sans lots, ou un seul geste | Une story |
| Un log, une trace, un message d'erreur, le récit d'un incident | Un bug |
| Une note, un message, une idée courte | Une story, ou `specify` d'abord si le besoin est large |
| Le numéro d'une issue | Rien : propose `issue-update`, `issue-split` ou `issue-ready` |

Annonce en une phrase le type d'issue que tu proposes, et pourquoi. L'artisan peut en choisir un autre. Si le besoin est trop large ou trop flou pour tenir dans une issue, dis-le et propose `specify` d'abord.

## Les étapes

1. Lis la source et les ADR du dépôt.
2. Pose tes questions, courtes : seulement sur ce que la source ne dit pas et dont l'issue a besoin (les questions utiles de chaque gabarit).
3. Rédige l'issue avec son gabarit. L'artisan valide chaque critère un par un.
4. **Cherche un doublon** : une issue ouverte au titre proche. S'il y en a une, montre-la et propose `issue-update` à la place.
5. Montre l'aperçu et attends le « oui ».
6. Crée l'issue avec `gh`, puis donne son numéro et son lien.
7. Propose la suite, sans la lancer : `issue-split` pour une épic, `issue-ready` pour une story ou un bug.

Une issue créée n'est pas ready : elle le devient avec `issue-ready`, sur décision de l'artisan.
