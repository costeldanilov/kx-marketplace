# Le carnet de l'artisan

> Le journal de bord d'un développeur qui travaille avec des agents IA, et qui reste le pilote.

*English summary: a practitioner's logbook on working with AI agents and Claude Code: agents, context engineering, the harness, security and ISO 27001, what worked and what did not. Posts are written in French with a short English summary. Every claim points to evidence in this forge.*

## Pourquoi ce carnet

Les articles sur l'IA ne manquent pas. Ce carnet raconte autre chose : le travail réel, dans une vraie forge, avec ses réussites, ses échecs et ce qu'on a changé ensuite. Partager son propre travail, c'est la meilleure façon de transmettre un savoir-faire.

Le fil conducteur ne change pas : **le développeur est le pilote ; l'IA est son copilote.**

## Les règles du carnet

1. **Une preuve pour chaque affirmation.** Un épisode renvoie à quelque chose de vérifiable dans la forge : une PR, un commit, un hook, une spec ou un fichier du [lab](../fr/lab.md), une mesure. Un article lu ailleurs ne suffit pas.
2. **Ce qui n'a pas marché aussi.** Un échec raconté, avec ce qu'on a changé après, vaut plus qu'une réussite sans contexte.
3. **Le travail des autres est cité, jamais repris.** On renvoie vers leur dépôt ou leur page, on ne copie ni texte ni citation.
4. **Rien de confidentiel.** Aucun client, aucun employeur, aucun dépôt privé, aucun secret, aucune donnée de production.
5. **L'humain publie.** Chaque épisode passe par une PR, qu'un humain approuve et fusionne : fusionner, c'est publier. C'est la règle du lab appliquée au carnet.

## Les formats

| Format | Ce qu'il contient | Rythme visé |
| --- | --- | --- |
| Note de chantier | Ce qui a marché, ce qui a cassé, ce qu'on a changé | Chaque semaine, court |
| Article | Une pratique expliquée avec ses preuves | Une à deux fois par mois |
| Note de veille | Une nouveauté, et ce qu'elle a changé concrètement dans la forge | Quand elle le mérite |
| Récit | Le parcours et les convictions derrière l'atelier | Rarement |

## Les thèmes

`agents` · `context-engineering` · `harnais` · `securite-iso27001` · `claude-code` · `retours-d-experience` · `veille` · `parcours`

## Écrire un épisode

1. Copier [`_modele.md`](_modele.md) dans `AAAA/AAAA-MM-JJ-titre-court.md`.
2. Remplir l'en-tête, écrire, relier chaque affirmation à sa preuve.
3. Ouvrir une PR `journal/titre-court` ; l'épisode reste en `statut: brouillon` tant qu'il n'est pas relu.
4. Passer `statut: publie` et fusionner : l'épisode est publié.
5. Mettre à jour la navigation : la ligne du tableau ci-dessous, le lien « Dernier épisode » du [README du dépôt](../../README.md), et le lien « Épisode suivant » au bas de l'épisode précédent.

## Les épisodes

| Date | Titre | Format | Thèmes | Statut |
| --- | --- | --- | --- | --- |
| 2026-11-29 | [Épisode 1. La genèse : retour au jeu, avec l'IA en copilote](2026/2026-11-29-la-genese.md) | Récit | `parcours` | Publié |
| 2026-12-13 | [Épisode 2. Avant le code, le ticket](2026/2026-12-13-avant-le-code-le-ticket.md) | Récit | `agents` · `harnais` · `claude-code` · `retours-d-experience` | Publié |
