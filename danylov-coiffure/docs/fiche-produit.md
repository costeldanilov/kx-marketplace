# Fiche produit — D'AnyLovCoiffure

> L'application d'une coiffeuse à domicile, construite dans le lab, ticket par ticket.
> Toutes les données du lab sont inventées.

## L'idée

Ma femme est coiffeuse à domicile. Quand une cliente l'appelle, elle veut retrouver tout de suite sa fiche : ses coordonnées, ses derniers rendez-vous, les prestations faites et les produits utilisés.

Avant un rendez-vous, elle veut relire l'historique des douze derniers mois, les couleurs et les procédures, pour préparer la visite et savoir quoi proposer.

Aujourd'hui, ses informations vivent à plusieurs endroits : l'agenda du téléphone, les contacts, l'historique dans les SMS, un fichier Excel, et des fiches papier où elle aime prendre ses notes au stylo. Elle me demande une application depuis trois ans.

## Pour qui

Une seule utilisatrice : la coiffeuse. Elle s'en sert sur son téléphone, entre deux rendez-vous ou au moment où une cliente appelle, et sur une tablette, pour le confort de travail.

Les clientes ne touchent pas l'application. Elles ne prennent pas rendez-vous elles-mêmes et n'ont pas de compte.

## Ce que l'application fait

- **Retrouver une cliente tout de suite**, quand elle appelle : sa fiche avec ses coordonnées.
- **Voir ses derniers rendez-vous**, avec les prestations faites et les produits utilisés.
- **Préparer une visite** : relire l'historique des douze derniers mois, les couleurs et les procédures, pour savoir quoi proposer.
- **Tout réunir au même endroit** : ce qui vit aujourd'hui dans l'agenda, les contacts, les SMS, le fichier Excel et les fiches papier.
- **Après la première version — recevoir ce qu'elle partage** : depuis le téléphone, elle partage un SMS, un mail ou un document vers l'application, qui le range dans l'historique de la bonne cliente.
- **Après la première version — répondre depuis Gemini** : un serveur MCP permet à la coiffeuse de parler à l'application depuis Gemini, son assistant sur le téléphone.

## Ce qu'elle ne fait pas

- **Elle ne remplace pas l'agenda du téléphone.** Elle se synchronise avec lui dans les deux sens : les rendez-vous restent dans l'agenda que la coiffeuse utilise déjà.
- **Elle ne prend pas de rendez-vous pour les clientes.** Les clientes n'ont ni accès ni compte.

## Choix techniques

- **Front** : Angular et TypeScript.
- **Back** : .NET 10.
- **Cible** : son téléphone, un Pixel 8a, et sa tablette, une Pixel Tablet. L'application doit tourner de façon fluide sur les deux, avec des écrans adaptés à chacun. Ce besoin peut peser sur l'architecture et la pile, à trancher au plan d'implémentation.
- **Pourquoi cette pile** : une seule pile simple, connue de l'artisan, pour tout le produit.

## Données et règles

- **Dans le lab, des données inventées.** Le dépôt public ne contient que du code et des clientes fictives. Aucune vraie cliente n'entre dans le dépôt, un ticket, une capture ou un épisode.
- **L'usage réel tourne sur une installation séparée**, avec ses propres données, hors du lab.
- **RGPD** : les fiches contiennent des données personnelles de clientes (coordonnées, historique). Elles restent chez la coiffeuse et ne servent qu'à son activité.
- **Point d'attention pour le MCP** : passer par Gemini fait sortir des données de clientes vers un service tiers. À trancher avant de construire cette partie.

## Première version et premier epic

**La première version** : la fiche cliente, son historique, la préparation d'une visite et la synchronisation de l'agenda dans les deux sens.

**Le premier epic : la fiche cliente et son historique.** Tout le reste en dépend, et il se montre sans toucher à l'agenda.

Le découpage en user stories n'est pas écrit ici. Ce sont les skills du lab qui le produisent : `specify` pour la spec, `issue-create` et `issue-split` pour les issues, dans les issues de ce dépôt.

## Questions ouvertes

- **Comment l'application s'installe sur la Pixel Tablet et sur le Pixel 8a** : application web installable ou application empaquetée, avec la même base Angular.
- **L'agenda à synchroniser** : lequel, et comment on s'y connecte.
- **Où tourne l'installation réelle**, et comment ses données sont sauvegardées.
- **Gemini et le RGPD**, avant de construire le MCP.
