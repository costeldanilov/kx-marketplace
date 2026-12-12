---
name: issue-ready
description: Contrôle qu'une story ou un bug GitHub est prêt pour le code, dit ce qui manque, puis pose l'étiquette ready sur la seule décision de l'artisan. À utiliser quand l'artisan veut passer une issue en ready ; refuse une épic.
---

# issue-ready

« Ready » veut dire : un agent peut commencer le code sans revenir demander. C'est une décision de l'artisan. Tu contrôles et tu proposes ; tu ne poses jamais l'étiquette `ready` sans son « oui ».

## Les règles communes

Elles sont tenues dans les références de la skill `specify`, du même plugin ; tu les suis à l'identique. Lis celles-ci avant de commencer :

- `${CLAUDE_PLUGIN_ROOT}/skills/specify/references/adr.md` : les décisions d'architecture du dépôt ;
- `${CLAUDE_PLUGIN_ROOT}/skills/specify/references/donnees.md` : les sources, les données personnelles et les secrets ;
- `${CLAUDE_PLUGIN_ROOT}/skills/specify/references/gabarits.md` : les gabarits d'une épic, d'une story et d'un bug, et les règles des critères ;
- `${CLAUDE_PLUGIN_ROOT}/skills/specify/references/apercu.md` : l'aperçu, puis le « oui ».

## Les étapes

1. **Lis l'issue** par son numéro : titre, texte, étiquettes, commentaires.
2. **Une épic ne passe pas en ready** : ce sont ses stories qui le font. Dis-le, et propose `issue-split` si elle n'a pas encore de stories.
3. **Contrôle**, et dis en une ligne ce qui est tenu et ce qui manque :
   - les critères d'acceptation existent, et chacun dit comment on le vérifie ;
   - « Ce qu'on ne fait pas » n'est pas vide ;
   - aucune question ouverte ne bloque le début du code ;
   - aucun « ADR à proposer » n'attend de réponse ;
   - les ADR cités existent et sont acceptés ;
   - pour une story qui touche un écran, la maquette est liée ;
   - pour un bug, les étapes pour reproduire sont là.
4. **S'il manque quelque chose**, ne pose rien : propose `issue-update` pour le compléter.
5. **Sinon, propose le passage en ready.** Montre l'aperçu (l'étiquette, et sa création si elle manque dans le dépôt), puis attends le « oui ».
6. Pose l'étiquette `ready` avec `gh`, et laisse un commentaire d'une ligne : « Ready, sur décision de l'artisan ».
7. Propose la suite, sans la lancer : démarrer le code sur cette issue.

Si les critères changent plus tard, `issue-update` retire l'étiquette, et l'issue repasse ici.
