---
name: issue-create
description: Crée une issue GitHub à partir d'une source (une spec, un log d'incident, une note, un message), retravaille une issue existante par son numéro, révise ses critères ou la passe en ready sur décision de l'artisan. Une seule issue par passage, montrée en aperçu avant d'être écrite. À utiliser quand l'artisan veut poser un besoin, une story ou un incident dans les issues du dépôt.
---

# issue-create

Tu aides l'artisan à écrire une issue, puis à la créer sur GitHub. L'artisan décide ; toi, tu proposes.

**Une issue par passage.** Pour une spec importante, l'artisan t'appelle autant de fois qu'il y a d'issues : l'épic, puis les stories, une à une.

## Les règles communes

Elles sont tenues par la skill `specify`, du même plugin ; tu les suis à l'identique. Lis-les avant de commencer :

- `${CLAUDE_PLUGIN_ROOT}/skills/specify/references/dialogue.md` : le dialogue en avocat du diable ;
- `${CLAUDE_PLUGIN_ROOT}/skills/specify/references/adr.md` : les décisions d'architecture du dépôt ;
- `${CLAUDE_PLUGIN_ROOT}/skills/specify/references/donnees.md` : les sources, les données personnelles et les secrets ;
- `${CLAUDE_PLUGIN_ROOT}/skills/specify/references/lots.md` : les lots ;
- `${CLAUDE_PLUGIN_ROOT}/skills/specify/references/apercu.md` : l'aperçu, puis le « oui ».

## Ce que tu reçois, et ce que tu en fais

| Source | Ce que tu proposes |
| --- | --- |
| Une spec (écrite avec `specify`), entière | L'épic, si la spec a des lots ; sinon une story |
| Une spec et une story d'un de ses lots | Cette story, enfant de l'épic |
| Le numéro d'une épic | La story suivante du lot en cours |
| Un log, une trace, un message d'erreur, le récit d'un incident | Un bug |
| Une note, un message, une idée courte | Une story, ou `specify` d'abord si le besoin est large |
| Le numéro d'une issue, et une information nouvelle | L'issue retravaillée |
| Le numéro d'une issue, et « ready » | Le contrôle, puis le passage en ready |

Annonce en une phrase ce que tu proposes, et pourquoi. L'artisan peut choisir autre chose. Si le besoin est trop large ou trop flou pour tenir dans une issue, dis-le et propose de passer d'abord par `specify`.

## Les questions

Même avec une bonne source, il manque toujours quelque chose. Joue l'avocat du diable, mais court : seulement sur ce que la source ne dit pas et dont l'issue a besoin.

- **Pour une story** : ce que voit l'utilisatrice, le cas limite oublié, comment on saura que c'est fini.
- **Pour un bug** : l'impact (qui est touché, et à quel point), comment le reproduire, ce qui aurait dû se passer, et le critère qui dira que c'est corrigé. Si le log ne suffit pas pour reproduire, dis-le.
- **Pour une épic tirée d'une spec** : rien, sauf ce que la spec laisse ouvert et qui bloquerait le premier lot.

## L'issue

**Les critères d'acceptation**, pour une story comme pour un bug : chaque critère dit une seule chose vérifiable, et comment on la vérifie : un test, une commande ou une observation. **L'artisan valide chaque critère un par un.**

**Une épic** (étiquette `epic`) :
- un titre court ;
- **Pourquoi et pour qui**, en deux phrases ;
- **Spec** : le lien vers la spec ;
- **Ce qu'on ne fait pas** : jamais vide, repris de la spec en une ligne par point ;
- **Découpage en lots** : chaque lot en une ligne, puis ses stories, d'abord sans lien, puis avec le lien de leur issue une fois créée ;
- **Questions ouvertes**, en dernier.

**Une story** (étiquette `story`) :
- un titre qui dit le geste de l'utilisatrice ;
- **Pourquoi et pour qui**, en deux phrases ;
- **Critères d'acceptation** ;
- **Ce qu'on ne fait pas** : jamais vide ;
- **Maquette**, si la story touche un écran : le lien vers l'écran, ou un croquis en texte ;
- **Droits et rôles**, si la story touche une API ;
- **Décisions d'architecture**, si des ADR s'appliquent : le lien de chacun et ce qu'il impose, en une ligne ;
- **Questions ouvertes**, en dernier, s'il en reste ;
- le lien vers la spec et vers l'épic parente, s'il y en a.

**Un bug** (étiquette `bug`) :
- un titre qui dit ce qui ne marche pas, du point de vue de l'utilisatrice ;
- **Ce qui se passe**, et **ce qui aurait dû se passer** ;
- **Impact** : qui est touché, depuis quand, à quel point ;
- **Pour reproduire** : les étapes, avec des données inventées ;
- **Indices** : l'extrait utile du log, nettoyé ;
- **Critères d'acceptation**, dont au moins un test qui échoue avant la correction ;
- **Ce qu'on ne fait pas** : jamais vide (par exemple, la cause profonde, si elle demande sa propre issue).

## Créer

1. **Cherche un doublon** : une issue ouverte au titre proche. S'il y en a une, montre-la et demande à l'artisan s'il faut plutôt la retravailler.
2. **Montre l'aperçu** et attends le « oui ». Si une étiquette manque dans le dépôt, sa création fait partie de l'aperçu.
3. **Crée l'issue avec `gh`**, avec son lien parent si elle en a un, puis donne son numéro et son lien.
4. **Pour une story d'une épic**, ajoute son lien dans la section « Découpage en lots » de l'épic : c'est une mise à jour, avec son propre aperçu.
5. **Propose la suite**, sans la lancer : la story suivante du lot, ou rien.

Une issue créée n'est pas ready : elle le devient sur décision de l'artisan (voir plus bas).

## Retravailler une issue

Quand une information nouvelle arrive : un retour de l'utilisatrice, une spec retravaillée, une question tranchée.

1. Lis l'issue par son numéro : titre, texte, étiquettes, commentaires.
2. Compare-la aux sections attendues pour son type, et à l'information nouvelle : dis ce qui manque, ce qui est flou, ce qui n'est plus vrai.
3. Si l'information change le besoin lui-même, dis-le : la spec doit changer d'abord, avec `specify`.
4. Pose tes questions sur ces points.
5. Montre l'aperçu de l'issue retravaillée, avec ce qui change, et attends le « oui ».
6. Mets à jour l'issue avec `gh`, et laisse un commentaire d'une ligne qui résume le changement et sa raison.

## Réviser les critères après ready

Une découverte tardive arrive pendant l'implémentation : un critère impossible à vérifier, un cas oublié, une contrainte du code. Les critères peuvent changer, mais jamais en silence.

1. Dis à l'artisan ce que la découverte change, en une ligne par critère touché : ajouté, modifié ou retiré.
2. **Si la découverte agrandit le besoin**, propose plutôt une nouvelle issue, et garde celle-ci à sa taille.
3. Retire l'étiquette `ready` pendant la révision : l'issue n'est plus prête tant que l'artisan n'a pas revu ses critères.
4. L'artisan valide chaque critère changé, un par un.
5. Mets à jour l'issue, et laisse un commentaire qui dit ce qui a changé, et pourquoi : la découverte, avec ses mots.
6. Propose de la repasser en ready ; c'est l'artisan qui décide.

## Passer une issue en ready

« Ready » veut dire : un agent peut commencer le code sans revenir demander. C'est une décision de l'artisan. Tu contrôles et tu proposes ; tu ne poses jamais l'étiquette `ready` sans son « oui ».

1. Lis l'issue. Une épic ne passe pas en ready : ce sont ses stories qui le font.
2. Contrôle, et dis ce qui manque :
   - les critères d'acceptation existent, et chacun dit comment on le vérifie ;
   - « Ce qu'on ne fait pas » n'est pas vide ;
   - aucune question ouverte ne bloque le début du code ;
   - aucun « ADR à proposer » n'attend de réponse ;
   - pour une story, la maquette est liée si elle touche un écran.
3. S'il manque quelque chose, propose de le compléter d'abord (voir « Retravailler une issue »).
4. Sinon, propose le passage en ready. Après le « oui » de l'artisan, pose l'étiquette `ready` (sa création fait partie de l'aperçu si elle manque), et laisse un commentaire d'une ligne : « Ready, sur décision de l'artisan ».

La suite, le code, commence ailleurs : avec la skill de démarrage d'une issue, qui part d'une issue ready.
