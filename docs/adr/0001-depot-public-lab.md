# 0001. Le dépôt public est un lab, avec un seul plugin

- **Date** : 2026-12-02
- **Statut** : accepté
- **Portée** : lab
- **Proposé par** : Claude (claude-opus-5-5), consigné après coup le 2026-12-08, d'après l'historique (`dc5c6ae`, `ace9074`)
- **Décidé par** : l'artisan, le 2026-12-02 ; confirmé le 2026-12-08

## Contexte

Jusqu'à fin novembre 2026, le dépôt public publiait une spécification détaillée et plusieurs plugins, dont trois kits .NET. Il suivait ainsi la caisse à outils complète de l'artisan, qui vit dans un atelier privé. Le carnet de l'artisan, lui, veut montrer le chemin parcouru, essai par essai : « Un code fini ne dit rien du chemin parcouru » (épisode 1).

## Décision

Le dépôt public est le lab du carnet de l'artisan. Il ne publie qu'un plugin, `kx-lab`, qui se remplit épisode après épisode. La caisse à outils complète reste dans l'atelier privé. La CI refuse tout autre plugin que `kx-lab`.

## Options écartées

- **Publier la caisse à outils complète** : le dépôt public aurait dû suivre un produit privé, et un code livré d'un bloc ne montre pas le chemin.
- **Garder la spécification publique détaillée** : elle engageait publiquement sur un plan privé. Elle est retirée le 30 novembre (`dc5c6ae`) et reste dans l'historique git.

## Conséquences

- Ce qui entre dans le lab sert un épisode du carnet ([docs/fr/lab.md](../fr/lab.md)).
- Le marketplace ne liste que `kx-lab`, et le contrôle de la CI (« Le lab ne contient que le plugin kx-lab ») bloque toute autre publication.
- Les termes propres à l'atelier privé ne doivent pas entrer dans le lab : voir l'[ADR 0002](0002-termes-reserves-en-ci.md).
- L'application fil rouge, D'AnyLovCoiffure, vit dans le lab, parce qu'elle sert de terrain aux essais.
