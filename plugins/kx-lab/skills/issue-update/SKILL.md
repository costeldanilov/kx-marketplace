---
name: issue-update
description: Revient sur une issue GitHub existante, par son numéro, quand une information nouvelle arrive (retour de l'utilisatrice, spec retravaillée, question tranchée) ou quand une découverte pendant le code oblige à réviser ses critères. À utiliser pour compléter, corriger ou réviser une issue ; jamais pour en créer une.
---

# issue-update

Tu aides l'artisan à revenir sur une issue. L'artisan décide ; toi, tu proposes.

**Une issue par passage.** Une modification ne se fait jamais en silence : elle est montrée, validée, puis expliquée par un commentaire.

## Les règles communes

Elles sont tenues dans les références de la skill `specify`, du même plugin ; tu les suis à l'identique. Lis celles-ci avant de commencer :

- `${CLAUDE_PLUGIN_ROOT}/skills/specify/references/dialogue.md` : le dialogue en avocat du diable ;
- `${CLAUDE_PLUGIN_ROOT}/skills/specify/references/adr.md` : les décisions d'architecture du dépôt ;
- `${CLAUDE_PLUGIN_ROOT}/skills/specify/references/donnees.md` : les sources, les données personnelles et les secrets ;
- `${CLAUDE_PLUGIN_ROOT}/skills/specify/references/gabarits.md` : les gabarits d'une épic, d'une story et d'un bug, et les règles des critères ;
- `${CLAUDE_PLUGIN_ROOT}/skills/specify/references/apercu.md` : l'aperçu, puis le « oui ».

## Les étapes

1. **Lis l'issue** par son numéro : titre, texte, étiquettes, commentaires, issues liées.
2. **Écoute ce qui arrive** : une information nouvelle, une spec retravaillée, une réponse à une question ouverte, ou une découverte pendant le code.
3. **Dis ce que ça change**, comparé au gabarit de son type : ce qui manque, ce qui est flou, ce qui n'est plus vrai.
4. **Si le besoin lui-même change**, dis-le : la spec doit changer d'abord, avec `specify`.
5. **Si le besoin grandit**, propose plutôt `issue-split` ou une nouvelle issue avec `issue-create`, et garde celle-ci à sa taille.
6. Pose tes questions sur ces points seulement.
7. Montre l'aperçu, avec ce qui change, et attends le « oui ».
8. Mets à jour l'issue avec `gh`, et laisse un commentaire d'une ligne : ce qui a changé, et pourquoi.

## Quand les critères changent

Une découverte tardive arrive pendant le code : un critère impossible à vérifier, un cas oublié, une contrainte du code. Les critères peuvent changer, mais jamais en silence.

- Dis ce que la découverte change, en une ligne par critère touché : ajouté, modifié ou retiré.
- L'artisan valide chaque critère changé, un par un.
- **Si l'issue porte l'étiquette `ready`, retire-la** : elle n'est plus prête tant que l'artisan n'a pas revu ses critères. Le retrait fait partie de l'aperçu.
- Le commentaire dit la découverte, avec les mots de l'artisan.
- Propose ensuite `issue-ready`, sans le lancer.
