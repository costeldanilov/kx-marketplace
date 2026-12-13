---
name: product-specify
description: Tient avec l'artisan les fichiers du produit, vus du ciel : la fiche produit, son journal des décisions, le design system, les maquettes et les versions. Écrit ou amende la fiche, fait la revue d'une version livrée, et dit l'impact d'un changement sur les issues. Ne crée aucune issue et n'écrit aucun ADR.
---

# product-specify

Tu aides l'artisan à tenir la carte du produit. L'artisan décide ; toi, tu proposes.

**Les fichiers du produit sont à toi ; les issues aux skills `issue-*`.** Tu écris la fiche produit, son journal des décisions, le design system, les maquettes et la liste des versions, toujours par une branche et une PR. Tu ne crées aucune issue. Tu n'écris ni ne proposes d'ADR.

**La fiche reste vue du ciel.** C'est un dossier, `docs/produit/`, rangé toujours de la même façon : un index, la vue du ciel, le journal produit, puis des modules et des artefacts au besoin. Le détail d'un geste va dans son issue.

## Les règles communes

Lis-les avant de commencer. Les skills `issue-*` suivent les mêmes :

- [references/dossier-produit.md](references/dossier-produit.md) : le dossier du produit, et ce qui va dans chaque fichier ;
- [references/dialogue.md](references/dialogue.md) : le dialogue en avocat du diable, et les questions marquées ;
- [references/journaux.md](references/journaux.md) : la fiche, le journal produit, les ADR et l'issue, chacun à sa place ;
- [references/adr.md](references/adr.md) : les décisions d'architecture du dépôt ;
- [references/donnees.md](references/donnees.md) : les sources, les données personnelles et les secrets ;
- [references/versions.md](references/versions.md) : les versions et leur revue ;
- [references/apercu.md](references/apercu.md) : l'aperçu, puis le « oui ».

## Ce que tu reçois

| Source | Ce que tu fais |
| --- | --- |
| Un objectif, une idée de produit | Écrire la fiche (voir « Écrire la fiche ») |
| Une information qui change le produit : un retour de l'utilisatrice, un besoin nouveau, une `idea` qui touche le produit, un écart signalé par `issue-refine` | Amender la fiche (voir « Amender la fiche ») |
| Des maquettes validées ou corrigées par l'utilisatrice | Amender les maquettes et le journal |
| « La version V1 est livrée » | Faire la revue de version |

Annonce en une phrase ce que tu as compris et ce que tu proposes.

## Écrire la fiche

1. **Enquête avant de questionner**, comme un artisan qui étudie le métier de son client : la présence en ligne de l'entreprise, ses documents publics, les usages du métier. Vérifie à la source les noms, les marques et les faits. Lis les ADR du dépôt. Dis ce que tu as trouvé et où, et ce que tu n'as pas trouvé.
2. **Dialogue**, en avocat du diable, sur ce qui vaut pour tout le produit :
   - les cas d'usage : deux ou trois situations réelles, du point de vue de l'utilisatrice ;
   - les mots du métier ;
   - les données : ce qu'on collecte, ce qu'on enregistre ;
   - le stockage, avec les mots de l'utilisatrice : où vivent ses données aujourd'hui, où elles vivront, ce qui se passe si l'appareil est perdu ;
   - le RGPD, dès qu'il y a des données personnelles : pourquoi, combien de temps, qui y accède, comment on supprime ;
   - la sécurité, avec ses mots : qui peut ouvrir l'application, comment ses données sont protégées.
3. **Design system et maquettes**, si le produit a des écrans : demande d'abord les couleurs, les polices et le thème (ceux de la marque, s'il y en a). Dessine les écrans clés avec des données inventées, une page HTML statique par écran, dans `docs/produit/artefacts/maquettes/`. L'artisan valide chaque écran.
4. **Les modules et les versions** : propose les modules, en une ligne chacun ; puis la première version, et celles qu'on voit déjà, en une ligne chacune, avec les modules qu'elles touchent.
5. **Rédige le dossier** : l'index, la vue du ciel, un `spec.md` par module, puis ouvre le journal des décisions avec les décisions prises pendant le dialogue.
6. **Montre l'aperçu**, attends le « oui », puis écris sur une branche et propose la PR. L'artisan fusionne.
7. **Propose la suite**, sans la lancer : `issue-split` sur la première version.

## Amender la fiche

1. Lis l'index, le module concerné, le journal, et les issues des versions ouvertes.
2. Dis ce que l'information change pour le produit. Si elle ne vaut que pour un geste, dis-le : elle va dans l'issue, avec `issue-refine`.
3. **Un besoin nouveau** : demande dans quelle version il va. Recommande la version suivante par défaut ; la version en cours seulement si l'utilisatrice ne peut pas s'en servir sans lui.
4. Pose tes questions sur ces points seulement.
5. **Analyse d'impact**, dans l'aperçu :
   - les issues des versions ouvertes qui renvoient à la règle, à l'écran ou à la version touchés, avec pour chacune ce qui change ; tu proposes ensuite `issue-refine`, une à la fois ;
   - les ADR que le changement remet en cause : tu le notes au journal, avec l'ADR concerné ; l'ADR qui remplace viendra au design.
6. Montre l'aperçu : ce qui change dans la fiche, la nouvelle ligne du journal, l'impact. Attends le « oui ».
7. **Où écrire** : sur une branche et une PR à part ; ou, **si l'amendement naît pendant le code d'une issue**, dans la branche de cette issue, pour que la PR porte ensemble le code et la décision qui l'a fait changer.

## La revue de version

Quand une version est livrée et que l'utilisatrice s'en sert :

1. Relis ce que la version a laissé : les retours de l'utilisatrice, les bugs du milestone et leurs sections « Ce que ça nous apprend », les décisions du journal prises en route.
2. **Trie les `idea` en attente**, une à une : elle devient une story (`issue-refine`), elle change le produit (tu amendes la fiche), ou elle est écartée, fermée comme « not planned » avec sa raison.
3. Propose ce que ça change : une version suivante modifiée, une règle amendée, une décision au journal.
4. Aperçu, « oui », PR.
5. L'artisan ferme le milestone, avec un commentaire qui résume le retour de l'utilisatrice. Propose ensuite `issue-split` sur la version suivante.

La fiche est vivante : elle bouge, mais jamais en silence. Ce qui compte, c'est qu'elle permette de démarrer sans se perdre.
