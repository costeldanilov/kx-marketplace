# 0006. Le back est une API .NET dans le tenant Azure de l'artisan

- **Date** : 2026-12-07
- **Statut** : accepté
- **Portée** : D'AnyLovCoiffure
- **Proposé par** : Claude (claude-opus-5-5) pendant le design technique (#17, PR #28)
- **Décidé par** : l'artisan, le 2026-12-07 ; confirmé le 2026-12-09

## Contexte

La coiffeuse veut les mêmes fiches sur son téléphone et sa tablette. La fiche produit prévoyait un échange par Google Drive, sans serveur. Mais le futur MCP pour Gemini exige un serveur, et un serveur ne peut pas lire un Drive chiffré sans la clé.

## Décision

- Une API web ASP.NET Core, en .NET 10, dans le tenant Azure de l'artisan, région France Central.
- Elle tourne sur Azure Container Apps et s'arrête au repos.
- Entra ID la protège : seule la coiffeuse, qui a le rôle `Coiffeuse`, y accède.
- Les secrets restent dans Key Vault, jamais dans le dépôt.

## Options écartées

- **Pas de back, échange par Google Drive** : rien à héberger, mais pas de place pour le MCP, et pas de source de vérité unique.

## Conséquences

- L'entreprise de l'artisan héberge des données personnelles : elle devient sous-traitante au sens du RGPD. Un contrat (article 28) est à signer avant l'usage réel.
- Il faut héberger et sécuriser l'API.
- L'épic #17 et la fiche produit, qui décrivent l'échange par Drive, sont à mettre à jour (story à part).
- Le plugin `csharp-lsp` devient utile : son ajout est à décider (voir l'ADR 0005).
