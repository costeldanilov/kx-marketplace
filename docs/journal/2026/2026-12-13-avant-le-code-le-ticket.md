---
titre: "Avant le code, le ticket"
episode: 2
date: 2026-12-13
format: recit
themes: [agents, harnais, claude-code, retours-d-experience]
statut: publie
preuves:
  - "PR #18 du lab : la skill ticket-specify, un commit par tour de la boucle (quatorze tours), la fiche produit de D'AnyLovCoiffure et ses maquettes"
  - "L'épic #17 et les stories #19 à #22 du lot 1, écrites avec la skill"
  - "La story #23, qui spécifie la skill avec la skill ; la story #24, la caisse à outils"
  - "PR #32 du lab : le quinzième tour, ticket-specify scindée en product-specify et les skills issue-*, après l'analyse en avocat du diable de vingt-deux cas d'usage (docs/fr/cas-d-usage-product-et-issues.md)"
  - "Les quatorze premiers tours ont été joués dans une session claude.ai menée depuis le téléphone, en suivant le texte de la skill ; l'animation de 46 secondes en reprend les moments (2026-12-13-une-skill-en-quatorze-tours.mp4)"
  - "L'essai réel, le 2026-12-13 : une session cloud neuve de Claude Code suit product-specify sur D'AnyLovCoiffure ; PR #33 (le dossier produit) et PR #34 (deux retouches) ; rapport de session : quinze questions dont dix sur le produit, huit contradictions trouvées, le plugin non chargé en session cloud, trois manques de la skill"
  - "La phrase prêtée à Einstein : aucune preuve qu'il l'ait dite ; première trace d'une phrase proche en 1966 : https://quoteinvestigator.com/2014/05/22/solve/ (lu le 2026-12-03)"
  - "Le stage de son fils en cuisine : récit de l'auteur"
  - "Le grill-me de Matt Pocock, source de l'avocat du diable : https://www.aihero.dev/skills-grill-me (lu le 2026-12-11)"
  - "Le post LinkedIn de Kristijan Kralj, le logiciel comme un atelier : https://www.linkedin.com/feed/update/urn:li:activity:7534518100373962752/ (lu le 2026-12-13)"
  - "Le billet de Liksi, une équipe sur le même chemin : https://blog.liksi.io/2026/12/10/software-factory-le-craftsmanship-reprend-la-main/ (lu le 2026-12-11)"
  - "La carte et le territoire : A field guide to Claude Fable 5, blog de Claude, juillet 2026 : https://claude.com/blog/a-field-guide-to-claude-fable-finding-your-unknowns"
  - "Les précautions qui s'accumulent : Prompting Claude Fable 5.2, documentation d'Anthropic : https://platform.claude.com/docs/build-with-claude/prompt-engineering/prompting-claude-fable-5-2"
resume_en: "For three years, my wife, a home hairdresser, has been asking me for an app. From my phone, I finally started: not with code, but with the ticket. The story of a ticket skill built in fourteen rounds of critique, split into five after a fifteenth, and tried by an agent with no context."
---

# Avant le code, le ticket

*English summary: for three years, my wife, a home hairdresser, has been asking me for an app. From my phone, I finally started: not with code, but with the ticket. This is the story of a ticket skill built in fourteen rounds of critique, split into five skills after a fifteenth, and then tried by an agent that knew nothing of our discussions.*

**En une phrase** : ma femme me demande une application depuis trois ans, je m'y suis enfin mis, et j'ai commencé par le ticket.

## Une application qu'on me demande depuis trois ans

Ma femme est coiffeuse à domicile. Son entreprise s'appelle D'AnyLovCoiffure. Depuis trois ans, elle me demande une application. Depuis trois ans, elle attend. Le cordonnier est toujours le plus mal chaussé.

Son besoin tient pourtant en quelques phrases. Quand une cliente appelle, elle veut retrouver tout de suite sa fiche, ses derniers rendez-vous, les prestations faites et les produits utilisés. La veille d'une visite, elle veut relire les douze derniers mois. Aujourd'hui, ses informations vivent à plusieurs endroits : l'agenda du téléphone, les contacts, les SMS, un fichier Excel. Et des fiches papier, parce qu'elle aime toujours prendre ses notes au stylo.

Dans l'[épisode 1](2026-11-29-la-genese.md), j'avais promis d'avancer ticket par ticket, avec une IA pour apprentie. Il me fallait un vrai besoin, avec une vraie cliente qui ne sait pas toujours exactement ce qu'elle veut. Je l'avais à la maison. Elle a accepté d'apparaître ici. Les données du lab, elles, sont inventées.

## Depuis mon téléphone

Pendant vingt ans, j'ai écrit mes spécifications devant mon PC. Le premier week-end de décembre, je les ai écrites sur mon téléphone. Tard le soir, tôt le matin, parfois au milieu de la nuit. La fiche produit, la skill, les tickets, les maquettes, et même les pull requests.

Pour moi, c'est un vrai changement de méthode. Avant, préparer un projet voulait dire s'installer devant le poste, ouvrir l'IDE, le tracker et le dépôt. Cette fois, presque tout s'est passé dans une conversation avec Claude, dans claude.ai. Comprendre le besoin et écrire les tickets ne demande pas d'environnement de développement. Le poste, je le garde pour coder.

[![Une skill ticket en quatorze tours : la session en 46 secondes](2026-12-13-une-skill-en-quatorze-tours.jpg)](2026-12-13-une-skill-en-quatorze-tours.mp4)

*Les quatorze premiers tours, en 46 secondes. C'est une reconstitution, montée le 8 décembre : les phrases sont celles de la session, resserrées. Cliquez sur l'image pour voir l'animation.*

Une conversation oublie vite, pourtant. Ce qui tient tout ça, c'est mon journal des décisions. Je le tiens depuis le premier jour. Chaque décision a un numéro, une date et sa raison. On ne la réécrit jamais : une nouvelle décision vient l'amender. Il a même reçu une décision sur la voix du texte que vous lisez. Mon premier brouillon était trop haché :

> **C46 — La voix de référence, c'est celle de l'épisode 1.** Un récit dans l'ordre des faits, un fil qui revient, des phrases liées, peu de listes, aucune idée répétée. Amende C10, dont les « phrases courtes » avaient poussé vers une suite de maximes.

À chaque nouvelle conversation, l'agent relit ce journal avant de proposer quoi que ce soit.

Après l'[épisode 1](2026-11-29-la-genese.md), quelqu'un m'a écrit que l'artisanat logiciel était mort. Je crois surtout que la caisse à outils a changé. Je ne suis pas le seul à le voir ainsi. Pour [Kristijan Kralj](https://www.linkedin.com/feed/update/urn:li:activity:7534518100373962752/), le logiciel part chaque fois d'un besoin flou qu'il faut démêler : on monte d'un cran avec l'IA, mais on reste dans un atelier. Pour ce projet, j'ai mis dans ma caisse de quoi préparer, coder, tester et relire, avec quelques garde-fous. Je l'ouvrirai en grand au moment de coder. Ici, je ne parle que du premier outil, celui qu'on sort avant les autres.

## Mesurer sept fois

Un vieux proverbe dit : mesure sept fois, coupe une fois. Le bois coupé trop court ne repousse pas. On prête à Einstein une idée voisine : s'il avait une heure pour résoudre un problème, il en passerait presque toute à le comprendre. Il n'y a [aucune preuve](https://quoteinvestigator.com/2014/05/22/solve/) qu'il l'ait dite. Tant pis, l'idée est bonne quand même.

Dans la vraie vie, on n'a jamais un ticket bien rédigé dès le début. Jamais. Et pour moi, c'est aujourd'hui le point le plus sensible, au moment où tout le monde cherche à automatiser au maximum la production de logiciel avec des agents. Avec les modèles actuels, j'estime qu'un ticket bien rédigé, c'est déjà 80 % de chances de réussite. Le reste, l'agent sait le faire.

Avec les agents, on est pourtant tenté de faire l'inverse. On écrit deux phrases. L'agent produit quelque chose qui n'est pas tout à fait ça. On corrige, on relance, et on découvre ce qu'on voulait vraiment, une correction à la fois. On n'a pas gagné de temps, on l'a déplacé. Et un agent qui comprend mal se trompe vite, et loin.

Alors, avant d'écrire une ligne de code pour ma femme, j'ai écrit sa fiche produit. Pour qui, ce que l'application fait, ce qu'elle ne fait pas, ses données, sa première version. Puis j'ai voulu que l'agent m'aide à en tirer des tickets.

## Une skill en quatorze tours

Je n'ai pas écrit la skill d'un seul jet. Je l'ai construite avec l'agent, en boucle. Une version courte, un essai sur la fiche de ma femme, ma critique, une correction. Et on recommence. Chaque tour est un commit, visible dans la [PR #18](https://github.com/costeldanilov/kx-marketplace/pull/18).

Le premier tour tenait en six étapes. Voici l'épic qu'il m'a proposée :

> **Fiche cliente et historique**
>
> Quand une cliente appelle, la coiffeuse retrouve sa fiche en quelques secondes : ses coordonnées, ses derniers rendez-vous, les prestations faites et les produits utilisés. Avant une visite, elle relit l'historique des douze derniers mois pour préparer ce qu'elle va proposer.

Propre. C'est la fiche, en plus court. La skill m'a ensuite montré la commande `gh` qu'elle allait lancer. Elle aurait échoué, d'ailleurs : l'étiquette `epic` n'existait pas dans le dépôt. Mais le vrai problème, c'est qu'elle n'avait posé aucune question. Elle écrivait ce qu'elle avait compris, et moi je validais en diagonale. Or ce sont les petits détails pas tranchés qui coûtent le plus cher à la fin d'une feature.

Au troisième tour, la skill a donc appris à jouer l'avocat du diable. Une question à la fois, avec sa réponse recommandée et sa raison. Et jamais une question dont la réponse est déjà dans la fiche. Sa toute première question :

> **Question 1.** Quand une cliente appelle, comment la coiffeuse retrouve-t-elle sa fiche : en tapant son nom ou son numéro dans une recherche, ou l'application doit-elle reconnaître le numéro qui appelle et ouvrir la fiche toute seule ?
>
> *Réponse recommandée* : une recherche par nom ou par numéro dans cette épic ; la reconnaissance de l'appel plus tard.
>
> *Raison* : reconnaître un appel entrant demande des droits sur le téléphone et touche au système Android. C'est le genre de détail qui fait déraper une épic à la fin.

L'idée n'est pas de moi. Elle vient du [*grill-me*](https://www.aihero.dev/skills-grill-me) de Matt Pocock, une skill minuscule où c'est l'agent qui pose les questions. Et je ne suis pas seul sur ce chemin. Chez Liksi, une équipe raconte la même démarche dans un [billet](https://blog.liksi.io/2026/12/10/software-factory-le-craftsmanship-reprend-la-main/) publié le 10 décembre. Leurs questions arrivent avec une réponse recommandée. L'agent vérifie lui-même les faits et laisse les décisions à l'humain. Et quand le résultat déçoit, c'est la skill qu'ils reprennent.

Voici ce que mes critiques sont devenues, dans le texte même de la skill :

```markdown
Règles du dialogue :
- une seule question à la fois, et tu attends la réponse ;
- chaque question vient avec ta réponse recommandée et sa raison ;
- ne pose jamais une question dont la réponse est déjà dans la fiche ou dans l'épic ;
- chaque réponse « plus tard » ou « pas dans ce ticket » rejoint tout de suite
  la liste de ce qu'on ne fait pas ;
- arrête-toi quand les points importants sont tranchés, ou quand l'artisan dit « assez ».
```

Au tour suivant, j'ai insisté sur ce qu'on ne fait pas. Je ne veux pas traiter l'agent comme un élève de CP, en le contrôlant à chaque ligne. Il est assez intelligent pour ça, et parfois plus créatif qu'on ne le pense. Je préfère lui donner une carte. Où on va, jusqu'où on va, et où sont les pièges qu'on connaît déjà. Le chemin, il le trouve. Chaque « plus tard » du dialogue part donc dans une liste qui n'est jamais vide. À la fin, celle de l'épic ressemblait à ça :

> **Ce qu'on ne fait pas**
> - La reconnaissance automatique de l'appel entrant : plus tard.
> - La dictée du rendez-vous dans Gemini : après la première version.
> - La synchronisation avec l'agenda du téléphone : épic suivante.
> - Les photos des coiffures : plus tard, avec leur propre décision RGPD.
> - La sauvegarde automatique : plus tard.

L'image de la carte n'est pas de moi. Anthropic l'emploie dans un [guide de terrain](https://claude.com/blog/a-field-guide-to-claude-fable-finding-your-unknowns) publié pour Fable 5. Nos prompts, nos skills et notre contexte forment la carte. Le code et ses contraintes, c'est le territoire. Tout ce que la carte ne dit pas, l'agent doit le deviner. Si elle est trop précise, il ne prend pas le meilleur chemin. Si elle est trop vague, il retombe sur les bonnes pratiques de n'importe quel projet. Le [guide de prompting de Fable 5.2](https://platform.claude.com/docs/build-with-claude/prompt-engineering/prompting-claude-fable-5-2) va dans le même sens. Il conseille de retirer les précautions dont la raison ne tient plus, et de garder la confirmation humaine pour ce qui est risqué ou irréversible. L'avocat du diable sert à ça : remplir les blancs de la carte.

Ensuite sont venus le stockage, le RGPD et la sécurité. Avec les mots de ma femme, pas ceux d'un architecte. Où sont ses données aujourd'hui ? Où seront-elles demain ? Et si le téléphone tombe dans l'évier ? Puis des maquettes, même approximatives. Un écran dessiné évite bien des allers-retours.

Mon tour préféré, c'est celui du sous-marin. Un artisan n'attend pas que son client lui apporte tout. Il va voir son métier. J'ai demandé à l'agent de retrouver les couleurs de la marque sur la fiche Google de ma femme. Il les a trouvées sur sa carte des prestations. Et, sans qu'on lui demande rien, il a remarqué que le nom de l'entreprise ne s'écrivait pas comme nous l'écrivions depuis la veille. Je ne l'avais pas vu.

![La fiche cliente, maquette approximative aux couleurs de la marque](2026-12-13-maquette-fiche-cliente.png)

Dernière leçon, de bon sens : on ne passe pas une semaine à tout spécifier. Le ticket finit par ses questions ouvertes, et elles n'empêchent pas de démarrer. Avant de créer quoi que ce soit, la skill mesure aussi le chantier. S'il est trop large, elle propose de le découper en lots.

## Onze stories d'un coup, puis la tablette

Avec ses dix premiers tours, la skill a produit l'[épic #17](https://github.com/costeldanilov/kx-marketplace/issues/17), « Fiche cliente et historique », en trois lots. Restait à la découper en user stories.

Elle m'en a proposé onze d'un coup. Je l'ai arrêtée. Personne ne valide onze décisions à la fois. Depuis, elle avance un lot à la fois, avec trois ou quatre stories au plus, et elle écrit le découpage dans l'épic. Le premier lot, celui des fiches, a donné quatre stories ([#19](https://github.com/costeldanilov/kx-marketplace/issues/19) à [#22](https://github.com/costeldanilov/kx-marketplace/issues/22)). Voici des extraits de la première, celle que lira l'agent qui codera :

> **Accéder à la liste des fiches et y chercher une cliente**
>
> **Pourquoi et pour qui** — Quand une cliente appelle, la coiffeuse doit retrouver sa fiche tout de suite, d'une main, pendant l'appel.
>
> **Critères d'acceptation**
> - Dès deux caractères tapés, la liste ne garde que les fiches dont le prénom, le nom ou le numéro contient le texte. *Vérifié par un test : « ca » ne garde que Camille.*
> - La recherche ne tient compte ni des majuscules, ni des accents, ni des espaces. *Vérifié par un test : « ines » trouve Inès.*
> - Quand la recherche ne trouve personne, l'écran affiche « Aucune cliente trouvée » et le bouton « Créer une fiche ». *Vérifié par un test avec un nom absent.*
>
> **Ce qu'on ne fait pas** — L'accueil, le tri par prochain rendez-vous, la recherche dans les notes, la reconnaissance de l'appel entrant.

Le dernier critère vient d'une question de la skill. Quand la recherche ne trouve personne, c'est souvent qu'une nouvelle cliente est au téléphone. C'est le bon moment pour créer sa fiche.

En plein découpage, ma femme est revenue avec un nouveau besoin : l'application aussi sur sa tablette. Dans un vrai projet, ça arrive tout le temps. On l'a ajoutée à la fiche, on a dessiné une maquette où la liste et la fiche tiennent sur un seul écran, et la skill a retravaillé l'épic. Puis on a repris le découpage.

Le dimanche matin, je me suis rendu compte que la skill elle-même n'avait pas de ticket. On l'a donc spécifiée avec elle. Elle a vu toute seule qu'un seul geste tenait en une story, et qu'il ne fallait pas d'épic. Quatorzième tour ([#23](https://github.com/costeldanilov/kx-marketplace/issues/23)).

## Le quinzième tour : une skill en devient cinq

Le week-end suivant, en pleine nuit, une idée m'est venue. Ma skill faisait trop de choses à la fois. Elle comprenait le besoin, écrivait l'épic, découpait et créait les tickets. Dans la vraie vie, ces gestes ne vont pas toujours ensemble. Un incident en production donne un ticket à partir d'un log, sans passer par une spec. Une idée notée entre deux rendez-vous n'est pas encore un besoin.

Alors j'ai mis l'agent en avocat du diable contre ma propre méthode. On a écrit vingt-deux situations de mon travail de tous les jours, et on les a reprises une par une. Trois idées en sont sorties.

La première : la fiche produit voit le produit d'en haut, et la story porte tout ce qu'il faut pour un geste. L'agent qui code et celui qui relit doivent tout trouver dans la story, sans aller lire ailleurs. Pour ne pas écrire deux fois la même chose, la story ne recopie pas la fiche. Elle écrit ce que la règle impose à son geste. La fiche dit « l'application marche sans réseau ». La story dit « la recherche marche en mode avion », avec un test.

La deuxième : plus d'épic. « C'est l'ancien monde », me suis-je dit. Pour un projet comme celui-là, avec un artisan et une seule utilisatrice, je garde la version. C'est la prochaine chose que ma femme pourra utiliser, et le moment où elle me fait son retour.

La troisième : en plein code, quand le plan change, on amende la story sans tout recommencer. Mais l'agent ne réécrit jamais seul les critères sur lesquels il sera jugé. Il s'arrête, il propose, et je décide.

Au bout du compte, une skill en est devenue cinq, en deux familles :

| Skill | Ce qu'elle fait |
| --- | --- |
| `product-specify` | Tient la fiche produit, vue du ciel, et son journal des décisions |
| `issue-create` | Note vite une story, un bug ou une idée |
| `issue-refine` | Spécifie l'issue en entier avant le code, et l'amende pendant |
| `issue-split` | Découpe une version en stories, ou une story trop grosse |
| `issue-ready` | Contrôle l'issue, puis la passe en ready, sur ma seule décision |

Les vingt-deux cas sont dans le lab, avec ce qu'on vérifie pour chacun : [la matrice des cas d'usage](../../fr/cas-d-usage-product-et-issues.md). Toute l'histoire est dans la [PR #32](https://github.com/costeldanilov/kx-marketplace/pull/32). La skill a donc changé avant même la première ligne de code.

## L'essai sans moi

Restait à savoir si ces skills marchaient sans moi. J'ai ouvert une session neuve de Claude Code sur le dépôt, sans rien lui dire de nos discussions. Je lui ai demandé de ranger le produit de ma femme avec `product-specify`.

Première surprise : le plugin ne s'est pas chargé dans cette session. L'agent a donc suivi le texte de la skill à la main, et il est allé au bout. Il a trouvé huit contradictions dans mes propres documents. La fiche gardait tout chez ma femme, par Google Drive, alors que mes décisions d'architecture avaient déjà choisi un serveur. Il m'a posé dix questions sur le produit, une à la fois, et j'ai tranché. Le résultat est dans la [PR #33](https://github.com/costeldanilov/kx-marketplace/pull/33).

Il a aussi raté des choses. Une phrase promettait trop après la perte d'un appareil, et c'est la relecture automatique de la PR qui l'a vue. Deux autres maladresses ont été relevées à la relecture.

Son [rapport de fin](../../fr/rapports/2026-12-13-product-specify-danylov-coiffure.md) dit ce qui lui a manqué. La skill sait écrire une fiche et l'amender, mais pas reprendre un produit qui existe déjà. Ce sera le seizième tour.

## Pourquoi une skill, et pas une simple discussion

Je me suis fait l'avocat du diable à moi-même. Si je peux réfléchir avec l'agent depuis mon téléphone et pousser directement dans mon dépôt, à quoi bon une skill ?

Pour un ticket unique, la discussion suffit. Mais ce week-end-là, l'agent avait tout mon contexte. Un agent neuf, dans un autre dépôt, n'en a aucun. Le premier tour montre ce qu'il produit sans méthode. La skill, elle, garde mes quatorze critiques. Elle donne aux tickets les mêmes sections, et elle vit avec le code.

Il y a aussi une scène qu'on connaît tous, d'un côté ou de l'autre de la table. Deux phrases dans un ticket, et plus tard : « c'était évident, tu aurais pu réfléchir un peu ». C'est une blague, bien sûr. Mais je l'ai entendue bien plus souvent que je ne l'aurais voulu. La skill pose les questions avant. Personne n'a à deviner après. Et en bonus, l'agent qui va coder aura l'air beaucoup moins bête.

La discussion, c'est l'atelier où on a fabriqué l'outil. La skill, c'est l'outil qu'on accroche au mur.

## La suite

Avant de coder, j'ai préparé la caisse à outils du lab ([#24](https://github.com/costeldanilov/kx-marketplace/issues/24)). Un lecteur qui clone le dépôt sur son poste retrouve les mêmes outils que moi. Le dépôt a aussi un CLAUDE.md court, que l'agent lit en l'ouvrant. Encore un morceau de la carte.

Ensuite viendra la première version de l'application. L'épisode 3 racontera le passage de l'issue au code : le brainstorming, le design technique, le plan des tâches, et des commits faciles à relire.

La boucle a déjà tourné une fois. Quatorze tours avant le code, puis un quinzième qui a scindé la skill en cinq. Les skills vont maintenant apprendre du code lui-même. Un agent qui bute sur une issue, un critère impossible à vérifier, une question oubliée qui ressurgit en pleine implémentation : chaque remarque reviendra les nourrir. L'issue suivante sera un peu meilleure. C'est une boucle d'apprentissage, pour l'apprentie comme pour moi.

Ma femme attend toujours son application. Mais pour la première fois en trois ans, elle a une fiche produit, des maquettes à ses couleurs et quatre stories qui attendent leur « ready ».

## Le chef décide du menu

Je termine par une histoire de la maison.

Mon fils a fait un stage de deux semaines en cuisine. Il y a appris à dresser les assiettes. Chaque jour, c'était le chef qui décidait du menu. Depuis qu'il est rentré, c'est lui qui décide de ce qu'on mange le soir. Et il pratique ce que le chef lui a transmis.

C'est la boucle que je cherche dans mon atelier. Le maître transmet. L'apprenti pratique sous son regard, et il apprend de chaque essai. Un jour, il décide à son tour. Avec les agents, la répartition est claire : les agents codent ; les humains les aident, et décident.

---

[← Tous les épisodes](../README.md) · [← Épisode précédent](2026-11-29-la-genese.md) · Épisode suivant : à venir
