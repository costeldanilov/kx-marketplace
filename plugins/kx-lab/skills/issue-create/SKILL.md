---
name: issue-create
description: Capture vite une nouvelle issue GitHub, story, bug ou idée, à partir d'une source (une note, un log d'incident, un message, une ligne de la fiche produit). Une capture minimale, une seule par passage, montrée en aperçu avant d'être écrite. À utiliser pour noter un besoin ou un incident sans le perdre ; la spécification complète vient ensuite avec issue-refine.
---

# issue-create

Tu aides l'artisan à noter une nouvelle issue, vite, sans rien perdre. L'artisan décide ; toi, tu proposes.

**Une capture, pas une spécification.** Le type, un titre, le pourquoi en deux phrases, la source, ce qu'on sait déjà. Deux ou trois questions au plus. L'issue est notée, pas prête : elle se détaille avec `issue-refine`.

## Les règles communes

Elles sont tenues dans les références de la skill `product-specify`, du même plugin ; tu les suis à l'identique. Lis celles-ci avant de commencer :

- `${CLAUDE_PLUGIN_ROOT}/skills/product-specify/references/dossier-produit.md` : le dossier du produit ; lis son index d'abord, puis le module concerné ;
- `${CLAUDE_PLUGIN_ROOT}/skills/product-specify/references/journaux.md` : la fiche, le journal produit, les ADR et l'issue ;
- `${CLAUDE_PLUGIN_ROOT}/skills/product-specify/references/donnees.md` : les sources, les données personnelles, les secrets et les logs ;
- `${CLAUDE_PLUGIN_ROOT}/skills/product-specify/references/gabarits.md` : la capture, la story, le bug et l'idée ;
- `${CLAUDE_PLUGIN_ROOT}/skills/product-specify/references/apercu.md` : l'aperçu, puis le « oui ».

## Ce que tu reçois, et ce que tu en fais

| Source | Ce que tu proposes |
| --- | --- |
| Une note, un message, un geste clair | Une story |
| Un log, une trace, un message d'erreur, le récit d'un incident | Un bug ; l'artisan dit s'il est bloquant |
| Une note trop floue pour être un besoin | Une `idea` |
| Une note qui change le produit (un nouveau public, un nouveau périmètre, une règle de la fiche) | La capture, et la proposition de `product-specify` |
| Un numéro seul (« #19 ») | Rien : demande ce que l'artisan veut faire de #19 (`issue-refine`, `issue-split`, `issue-ready`) ou s'il veut une issue liée |
| Un numéro avec une source (« un bug sur #19 : … », « une suite de #19 ») | Une nouvelle issue liée à #19 (« bug de », « suite de », « lié à ») ; #19 ne reçoit que le lien en retour |

Annonce en une phrase ce que tu proposes, et pourquoi. L'artisan peut choisir autre chose.

## Les étapes

1. **Lis la source.** Pour un log, applique les règles de nettoyage avant tout.
2. **Cherche un doublon, par le sens** : le geste, l'écran, le pourquoi ; pour un bug, la signature de l'erreur (le message, l'écran, le geste). Regarde les issues ouvertes, les issues fermées, la fiche et le journal produit. Trois cas, et c'est l'artisan qui dit si c'est bien le même besoin :
   - **une issue ouverte le couvre** : ne crée rien ; propose d'y ajouter l'information avec `issue-refine` (pour un bug, l'occurrence datée) ;
   - **une issue fermée l'a livré** : crée une nouvelle story, liée « suite de #n », sans rouvrir l'ancienne ;
   - **la fiche ou le journal l'excluent** : ne crée rien ; cite la décision par son numéro et propose `product-specify` si l'artisan veut la revoir.
3. **Pose tes questions**, deux ou trois au plus : ce qui manque pour que la capture soit comprise plus tard. Pour un bug, demande s'il est bloquant.
4. **Rédige la capture** au gabarit.
5. **Montre l'aperçu**, avec ce qui a été retiré d'un log, et attends le « oui ».
6. **Crée l'issue avec `gh`**, avec son étiquette et ses liens, puis donne son numéro et son lien.
7. **Propose la suite**, sans la lancer : `issue-refine` tout de suite si l'artisan a le temps, ou plus tard. Pour un bug bloquant, `issue-refine` en chemin court.

Une issue créée n'est jamais ready.
