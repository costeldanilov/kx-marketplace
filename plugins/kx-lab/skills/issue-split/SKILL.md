---
name: issue-split
description: Découpe une issue GitHub par son numéro, une épic en stories du lot en cours, ou une story trop grosse en plusieurs stories, en laissant l'artisan choisir de garder ou de fermer l'issue d'origine. À utiliser quand une épic doit être découpée, ou quand une story s'avère trop grosse.
---

# issue-split

Tu aides l'artisan à découper une issue. L'artisan décide ; toi, tu proposes.

## Les règles communes

Elles sont tenues dans les références de la skill `specify`, du même plugin ; tu les suis à l'identique. Lis celles-ci avant de commencer :

- `${CLAUDE_PLUGIN_ROOT}/skills/specify/references/dialogue.md` : le dialogue en avocat du diable ;
- `${CLAUDE_PLUGIN_ROOT}/skills/specify/references/adr.md` : les décisions d'architecture du dépôt ;
- `${CLAUDE_PLUGIN_ROOT}/skills/specify/references/donnees.md` : les sources, les données personnelles et les secrets ;
- `${CLAUDE_PLUGIN_ROOT}/skills/specify/references/lots.md` : les lots ;
- `${CLAUDE_PLUGIN_ROOT}/skills/specify/references/gabarits.md` : les gabarits d'une épic, d'une story et d'un bug, et les règles des critères ;
- `${CLAUDE_PLUGIN_ROOT}/skills/specify/references/apercu.md` : l'aperçu, puis le « oui ».

Lis l'issue par son numéro, puis suis le cas qui correspond à son type. Un bug se découpe comme une story.

## Une épic : les stories du lot en cours

1. **Lis l'épic**, sa spec et ses stories déjà créées. Si elle n'a pas de lots, propose-les d'abord, en une ligne chacun, et écris-les dans sa section « Découpage en lots » (aperçu, puis « oui »). Le passage s'arrête là.
2. **Propose les stories du lot en cours, et seulement celles-là** : trois ou quatre au plus, chacune en une phrase. L'artisan garde, corrige, fusionne ou retire.
3. **Une story à la fois**, dans l'ordre choisi par l'artisan : tes questions, puis la story rédigée avec son gabarit, et ses critères validés un par un.
4. Cherche un doublon, montre l'aperçu, attends le « oui », crée la story avec `gh`, enfant de l'épic.
5. Ajoute son lien dans la section « Découpage en lots » de l'épic : une mise à jour, avec son propre aperçu.
6. « Une autre story du lot ? » Chaque story a sa propre confirmation. Quand le lot est fini, propose `issue-ready` pour ses stories.

## Une story trop grosse

1. **Dis pourquoi elle est trop grosse**, et propose le découpage : deux stories ou plus, chacune livrable et vérifiable seule, en une phrase chacune. L'artisan garde, corrige ou retire.
2. **Propose les deux voies, et laisse l'artisan choisir.** Dis en une ligne ce que chacune garde et ce qu'elle casse :
   - **garder l'historique** : la story d'origine est réduite à une partie de son besoin ; les nouvelles stories lui sont liées. Ses liens, ses commentaires et une branche déjà ouverte restent valables ;
   - **fermer et remplacer** : la story d'origine est fermée, avec un commentaire qui renvoie aux nouvelles ; chacune renvoie à elle. L'historique repart propre, mais les liens vers l'ancienne pointent vers une issue fermée.
3. Rédige chaque story avec son gabarit. Les critères de l'issue d'origine sont répartis, aucun n'est perdu : dis où va chacun. L'artisan valide chaque critère un par un.
4. Montre l'aperçu de tout ce qui change : la story d'origine (réduite ou fermée) et chaque nouvelle story. Attends le « oui ».
5. Écris avec `gh` : les nouvelles stories, avec le même parent que l'origine s'il y en a un ; puis l'origine, réduite ou fermée, avec son commentaire. Si l'origine portait `ready`, retire-le : chaque story repasse par `issue-ready`.
6. Si l'épic parente a une section « Découpage en lots », mets-la à jour (aperçu, puis « oui »).
