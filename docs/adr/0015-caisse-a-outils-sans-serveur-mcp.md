# 0015. La caisse à outils déclare ses plugins, et aucun serveur MCP tant qu'il ne sert pas

- **Date** : 2026-12-31
- **Statut** : accepté
- **Portée** : lab
- **Proposé par** : Claude, pendant la revue de la PR #36, à la demande de l'artisan
- **Décidé par** : l'artisan, le 2026-12-31
- **Remplace** : l'[ADR 0005](0005-caisse-a-outils-du-projet.md)

## Contexte

L'ADR 0005 déclare six plugins et le serveur MCP de l'Angular CLI. Le dépôt ne contient encore aucun code Angular : le serveur ne sert à rien aujourd'hui. Or tout clone qui l'approuve télécharge et lance un paquet npm à chaque session. Un outil déclaré mais inutile est un risque sans contrepartie.

## Décision

- `.claude/settings.json` déclare le marketplace officiel d'Anthropic et six plugins : `superpowers`, `frontend-design`, `playwright`, `typescript-lsp`, `code-review` et `security-guidance`. Rien ne change ici par rapport à l'ADR 0005.
- Le dépôt ne déclare plus de serveur MCP : `.mcp.json` est supprimé.
- Un outil entre dans la caisse quand le dépôt contient de quoi s'en servir, pas avant.
- Ce que le dépôt ne peut pas faire à la place du lecteur (installer `typescript-language-server`, activer Claude in Chrome et la revue Copilot) reste décrit dans le guide [Préparer son environnement](../fr/preparer-son-environnement.md).

## Options écartées

- **Garder le serveur, épinglé sur une version** : l'épinglage réduit le risque, mais le serveur ne sert toujours à rien. Essayé dans la PR #36, puis retiré.
- **Garder un `.mcp.json` vide** : un fichier qui ne déclare rien laisse croire qu'un serveur est attendu.

## Conséquences

- À l'ouverture d'un clone, Claude Code propose d'installer les plugins, et plus aucun serveur MCP.
- Le serveur MCP de l'Angular CLI pourra revenir avec le premier code Angular ([ADR 0008](0008-pwa-angular.md)), par un nouvel ADR, et sur une version fixe.
- Le plugin `typescript-lsp` est dans le même cas : il ne sert pas tant que le dépôt n'a pas de TypeScript. Le garder ou le retirer reste à décider.
- Ajouter le plugin `csharp-lsp` reste à décider (voir l'[ADR 0006](0006-back-dotnet-azure.md)).
- Un plugin ou un serveur MCP ajouté ou retiré passe par un nouvel ADR.
