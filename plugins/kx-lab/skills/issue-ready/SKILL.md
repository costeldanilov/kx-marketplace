---
name: issue-ready
description: Contrôle qu'une story ou un bug GitHub est prêt pour le code, dit ce qui manque, puis pose l'étiquette ready sur la seule décision de l'artisan, en notant le commit de main sur lequel le contrôle a été fait. N'accepte que les stories et les bugs.
---

# issue-ready

« Ready » veut dire : un agent peut commencer le code sans revenir demander. C'est une décision de l'artisan. Tu contrôles et tu proposes ; tu ne poses jamais l'étiquette `ready` sans son « oui ».

## Les règles communes

Elles sont tenues dans les références de la skill `product-specify`, du même plugin ; tu les suis à l'identique. Lis celles-ci avant de commencer :

- `${CLAUDE_PLUGIN_ROOT}/skills/product-specify/references/dossier-produit.md` : le dossier du produit ; lis son index d'abord, puis le module concerné ;
- `${CLAUDE_PLUGIN_ROOT}/skills/product-specify/references/journaux.md` : la fiche, le journal produit, les ADR et l'issue ;
- `${CLAUDE_PLUGIN_ROOT}/skills/product-specify/references/adr.md` : les décisions d'architecture ;
- `${CLAUDE_PLUGIN_ROOT}/skills/product-specify/references/gabarits.md` : la story et le bug ;
- `${CLAUDE_PLUGIN_ROOT}/skills/product-specify/references/apercu.md` : l'aperçu, puis le « oui ».

## Les étapes

1. **Lis l'issue** par son numéro : titre, texte, étiquettes, milestone, commentaires.
2. **Seuls `story` et `bug` passent en ready.** Tout le reste est refusé, avec le bon geste proposé :
   - une `idea` : `issue-refine` pour en faire une story, ou `product-specify` si elle change le produit ;
   - une version (milestone) : ce sont ses stories qui passent en ready ; `issue-split` si elle n'en a pas encore ;
   - une issue sans étiquette de type : `issue-refine`.
3. **Contrôle**, et dis en une ligne ce qui est tenu et ce qui manque :
   - les critères d'acceptation existent, et chacun dit comment on le vérifie ;
   - « Ce qu'on ne fait pas » n'est pas vide, et nomme au moins une tentation, ou porte les mots de l'artisan qui dit qu'il n'y en a aucune ;
   - chaque question ouverte porte une marque, et aucune n'est marquée bloquante ;
   - aucun écart n'est signalé avec la fiche ou le journal produit ;
   - tout écart avec un ADR est écrit dans « Décisions », avec l'ADR concerné et sa raison (il ne bloque pas : il se tranche au design) ;
   - les fichiers cités par leur chemin (fiche, journal, ADR, maquette) existent ;
   - pour une story qui touche un écran, la maquette est liée ;
   - pour un bug, les étapes pour reproduire et le test qui doit échouer sont là.

   **Pour un bug déclaré bloquant**, ne contrôle que l'impact, la reproduction, ce qui aurait dû se passer et le test qui doit échouer.
4. **S'il manque quelque chose**, ne pose rien : dis quoi, et propose `issue-refine`. Une question sans marque, fais-la marquer par l'artisan.
5. **Sinon, propose le passage en ready.** Montre l'aperçu : l'étiquette (et sa création si elle manque), et le commentaire. Attends le « oui ».
6. Pose l'étiquette `ready` avec `gh`, et laisse le commentaire : « Ready, sur décision de l'artisan. Contrôlé sur le commit `<sha>` de main. » Le commit permettra au démarrage de voir ce qui a changé depuis.
7. Propose la suite, sans la lancer : démarrer le code.

Si les critères changent avant le code, `issue-refine` retire l'étiquette, et l'issue repasse ici. Pendant le code, l'amendement léger ne la retire pas.
