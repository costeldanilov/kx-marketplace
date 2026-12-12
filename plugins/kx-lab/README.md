# kx-lab

Le plugin du lab. Il réunit les essais racontés dans le [carnet de l'artisan](../../docs/journal/README.md) : ce qu'on a tenté avec Claude Code, ce qui a marché et ce qui n'a pas marché.

Installer :

```bash
claude plugin marketplace add costeldanilov/kx-marketplace
claude plugin install kx-lab@kx-marketplace
```

Il ne contient rien de propre à un projet ou à une entreprise.

État : version 0.3.0. Il se remplit épisode après épisode.

## Ce qu'il contient

- **`specify`** : mène avec l'artisan, en avocat du diable, le travail de spécification d'un besoin jusqu'à une spec fonctionnelle écrite. Ne crée aucune issue.
- **`issue-create`** : crée une issue GitHub à partir d'une source (une spec, un log d'incident, une note), ou retravaille une issue existante. Une issue par passage.

Les deux skills viennent de `ticket-specify` (essai 01, issue #23), scindée en deux : comprendre le besoin d'un côté, écrire l'issue de l'autre. On peut enchaîner `specify` puis `issue-create`, ou créer une issue directement, par exemple depuis le log d'un incident. Leurs règles communes (le dialogue, les ADR, les données, les lots, l'aperçu) vivent une seule fois, dans `skills/specify/references/`.

Les situations pour les essayer, dans quel ordre et comment y revenir : [cas d'usage de specify et issue-create](../../docs/fr/cas-d-usage-specify-issue-create.md).
