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

Deux familles, comme dans la vraie vie : les fichiers du produit d'un côté, les issues de l'autre.

- **`product-specify`** : tient avec l'artisan la fiche produit vue du ciel, son journal des décisions, le design system, les maquettes et les versions, par PR. Fait la revue d'une version livrée et dit l'impact d'un changement. Ne crée aucune issue, n'écrit aucun ADR.
- **`issue-create`** : capture vite une story, un bug ou une idée, depuis une note, un log d'incident ou un message. Une capture minimale, jamais ready.
- **`issue-refine`** : spécifie une issue en entier avant le code, en avocat du diable ; porte l'amendement léger de ses critères pendant le code ; fusionne deux doublons.
- **`issue-split`** : crée les stories d'une version, une par tour, ou découpe une story trop grosse ; l'artisan choisit de garder ou de fermer l'issue d'origine.
- **`issue-ready`** : contrôle qu'une story ou un bug est prêt pour le code, puis pose l'étiquette `ready` sur la seule décision de l'artisan.

Ces skills viennent de `ticket-specify` (essai 01, issue #23), découpée selon les responsabilités. On les enchaîne : `product-specify`, `issue-split`, `issue-refine` et `issue-ready` pour un besoin nouveau ; `issue-create`, `issue-refine` et `issue-ready` pour un petit geste ou un incident. La fiche dit ce qui vaut pour tout le produit ; l'issue dit tout ce qu'il faut pour un geste, sans recopier la fiche. Le lab suit un flux kanban : pas d'épic, et une version (un milestone GitHub) est la prochaine chose que l'utilisatrice pourra utiliser.

Leurs règles communes (le dossier du produit, le dialogue, les journaux, les ADR, les données, les versions, les gabarits, l'aperçu) vivent une seule fois, dans `skills/product-specify/references/`.

Les situations pour les essayer, dans quel ordre et comment y revenir : [cas d'usage de product-specify et des skills issue](../../docs/fr/cas-d-usage-product-et-issues.md).
