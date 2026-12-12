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
- **`issue-create`** : crée une issue GitHub, épic, story ou bug, à partir d'une source : une spec, un log d'incident, une note. Une issue par passage.
- **`issue-update`** : revient sur une issue quand une information nouvelle arrive, ou révise ses critères après une découverte pendant le code.
- **`issue-split`** : découpe une épic en stories du lot en cours, ou une story trop grosse ; l'artisan choisit de garder ou de fermer l'issue d'origine.
- **`issue-ready`** : contrôle qu'une story ou un bug est prêt pour le code, puis pose l'étiquette `ready` sur la seule décision de l'artisan.

Ces skills viennent de `ticket-specify` (essai 01, issue #23), découpée selon les responsabilités : comprendre le besoin, créer, revenir, découper, décider que c'est prêt. On les enchaîne comme dans la vraie vie : `specify`, puis `issue-create`, `issue-split` et `issue-ready` pour un besoin nouveau ; `issue-create` seul pour un incident depuis un log. Leurs règles communes (le dialogue, les ADR, les données, les lots, les gabarits, l'aperçu) vivent une seule fois, dans `skills/specify/references/`.

Les situations pour les essayer, dans quel ordre et comment y revenir : [cas d'usage de specify et des skills issue](../../docs/fr/cas-d-usage-specify-et-issues.md).
