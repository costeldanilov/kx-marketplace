# 0005. La caisse à outils est déclarée par le projet

- **Date** : 2026-12-07
- **Statut** : remplacé par [0015](0015-caisse-a-outils-sans-serveur-mcp.md)
- **Portée** : lab
- **Proposé par** : Claude (claude-opus-5-5) pendant la story #24 ; consigné le 2026-12-08, d'après les commits `3201fa4`, `8fe5d81` et `7441354`
- **Décidé par** : l'artisan, le 2026-12-07 ; confirmé le 2026-12-08

## Contexte

Un lecteur qui clone le lab doit retrouver les outils de l'artisan, et savoir ce qui reste à faire de son côté. Des plugins installés seulement sur le poste de l'artisan ne suivent pas le dépôt.

## Décision

- `.claude/settings.json` déclare le marketplace officiel d'Anthropic et six plugins : `superpowers`, `frontend-design`, `playwright`, `typescript-lsp`, `code-review` et `security-guidance`. Leurs noms et leurs sources ont été vérifiés dans le manifeste du marketplace avant d'être déclarés.
- `.mcp.json` déclare le serveur MCP de l'Angular CLI (`npx -y @angular/cli mcp`).
- Ce que le dépôt ne peut pas faire à la place du lecteur (installer `typescript-language-server`, activer Claude in Chrome et la revue Copilot) est décrit dans le guide [Préparer son environnement](../fr/preparer-son-environnement.md).

## Options écartées

- **Laisser chacun installer ses plugins** : le lecteur ne retrouve pas la caisse de l'artisan.
- **`claude-security` à la place de `security-guidance`** : une équipe d'agents qui audite tout le code, plus lourde. `security-guidance` signale les failles pendant l'écriture, comme la story le demandait.
- **`pr-review-toolkit` à la place de `code-review`** : la story demandait le plugin officiel de code review.

## Conséquences

- À l'ouverture d'un clone, Claude Code propose d'installer les plugins et d'approuver le serveur MCP.
- Le LSP C# avait été écarté tant que le back .NET n'était pas décidé. Le back .NET est maintenant retenu (voir l'ADR du back) : ajouter le plugin `csharp-lsp` est à décider.
- Un plugin ajouté ou retiré passe par un nouvel ADR.
