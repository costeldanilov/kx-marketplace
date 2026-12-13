# La vue du ciel — D'AnyLovCoiffure

> Toutes les données du lab sont inventées.

## L'idée

Ma femme est coiffeuse à domicile. Quand une cliente l'appelle, elle veut retrouver tout de suite sa fiche : ses coordonnées, ses derniers rendez-vous, les prestations faites et les produits utilisés.

Avant un rendez-vous, elle veut relire l'historique des douze derniers mois, les couleurs et les procédures, pour préparer la visite et savoir quoi proposer.

Aujourd'hui, ses informations vivent à plusieurs endroits : l'agenda du téléphone, les contacts, l'historique dans les SMS, un fichier Excel, et des fiches papier où elle aime prendre ses notes au stylo. Elle me demande une application depuis trois ans.

## Pour qui

Une seule utilisatrice : la coiffeuse. Elle s'en sert sur son téléphone (un Pixel 8a), entre deux rendez-vous ou quand une cliente appelle, et sur sa tablette (une Pixel Tablet), pour le confort de travail. Les deux montrent les mêmes fiches.

Les clientes ne touchent pas l'application. Elles n'ont ni accès ni compte.

## Les situations réelles

- Une nouvelle cliente appelle. Après l'appel, la coiffeuse crée le contact dans son téléphone et le partage avec l'application : la fiche existe.
- Une cliente rappelle. La coiffeuse tape son nom ou son numéro, ouvre la fiche, saisit le rendez-vous avec les notes de l'appel.
- La veille d'un rendez-vous, elle relit l'historique : la dernière couleur, la formule, ce que la cliente avait trouvé trop chaud.
- Une cliente a réagi à une nouvelle coloration. La coiffeuse note le produit à éviter ; elle le relira avant chaque visite.
- Une cliente demande qu'on efface ses données. La coiffeuse supprime sa fiche et son historique.

## Ce que l'application fait

- **Retrouver une cliente tout de suite**, par son nom ou son numéro.
- **Tenir sa fiche** : prénom, nom, numéro, adresse.
- **Noter ses rendez-vous** : la date, les prestations, la couleur et la procédure, les produits, les notes.
- **Préparer une visite** : relire l'historique des douze derniers mois et les produits à éviter.
- **Tout réunir au même endroit**, sur son téléphone et sa tablette.

## Ce qu'on ne fait pas

- **Elle ne remplace pas l'agenda du téléphone.** Jusqu'à V4, la coiffeuse note chaque rendez-vous deux fois : dans l'application et dans son agenda. C'est une limite connue.
- **Elle ne prend pas de rendez-vous pour les clientes.**
- **Écrire à une cliente depuis l'application** : elle passe par les Messages ou le mail de son téléphone.
- **Sauvegarder sur Google Drive** : le serveur garde ses fiches.
- **Faire lire ou réécrire ses notes par une IA.**

Plus tard, sans numéro de version :

- recevoir ce qu'elle partage (un SMS, un mail, un document) ; ce jour-là, la fiche devra sans doute porter l'e-mail ;
- l'assistante, avec Gemini ou dans l'application (#30) ;
- la reconnaissance de l'appel entrant, et le partage de la transcription d'un appel ;
- les photos des coiffures, avec leur propre décision RGPD ;
- les factures d'achat des produits et les photos publiées sur Instagram ;
- la tablette d'écriture, pour garder les notes au stylo ;
- le rappel de fin de conservation ;
- l'accueil : en attendant, l'application s'ouvre sur la liste des fiches.

## Les règles qui valent partout

### Les données du lab

- Le dépôt public ne contient que du code et des clientes inventées. Aucune vraie cliente n'entre dans le dépôt, une issue, une capture ou un épisode.
- L'usage réel tourne sur une installation séparée, avec ses propres données, hors du lab.

### Où vivent ses données

- Ses fiches vivent sur ses deux appareils et sur un serveur tenu par l'artisan, en France ([ADR 0006](../../../docs/adr/0006-back-dotnet-azure.md), [ADR 0007](../../../docs/adr/0007-base-azure-sql-serverless.md)).
- L'application marche sans réseau ; les deux appareils se remettent d'accord dès qu'ils se parlent ([ADR 0009](../../../docs/adr/0009-hors-ligne-complet.md)).
- Si un appareil est perdu, elle se reconnecte sur un autre et retrouve tout ce que les appareils avaient déjà échangé avec le serveur. Ce qu'elle avait saisi sans réseau, juste avant, est perdu.

### RGPD

- **Pourquoi** : les fiches ne servent qu'à son activité.
- **Qui y accède** : elle seule dans l'application. L'artisan héberge le serveur : un contrat de sous-traitance est signé avant l'usage réel.
- **Combien de temps** : trois ans après le dernier rendez-vous. C'est elle qui supprime.
- **Comment on supprime** : elle supprime une fiche et tout son historique. La fiche disparaît tout de suite de l'appareil, puis de l'autre appareil et du serveur dès qu'ils se parlent. Elle peut survivre quelques jours dans les sauvegardes du serveur, qui s'effacent seules.
- **L'IA** : si une IA lit un jour ses fiches, elles ne servent pas à entraîner un modèle.
- **Les réactions à un produit** : on note le produit à éviter et ce qu'il faut faire, pas ce que la cliente a eu.

### Sécurité

- Elle seule peut ouvrir l'application : elle se connecte avec son compte Google ([ADR 0011](../../../docs/adr/0011-compte-google-invitee.md)).
- L'application demande son empreinte ou son visage, et se reverrouille seule quand elle ne s'en sert plus. Tant que ce verrou n'existe pas, elle ne s'en sert pas avec ses vraies clientes ([ADR 0012](../../../docs/adr/0012-ouvrir-hors-ligne.md) ; le détail attend l'[ADR 0013](../../../docs/adr/0013-verrou-application.md), proposé).
- Ses fiches sont chiffrées pendant le trajet et sur le serveur. Sur ses appareils, c'est le verrouillage d'Android qui les protège ([ADR 0010](../../../docs/adr/0010-chiffrement.md)).

## Le design system

Tiré de la carte des prestations de la marque.

| Rôle | Valeur |
| --- | --- |
| Accent, le fuchsia du logo | `#d81b72` ; clair `#fbe3ef` |
| Bandeaux bleu ciel, en capitales espacées | `#4a9be3` |
| En-tête bleu jean | `#3e5f8a` |
| Texte brun foncé | `#2e1f1a` ; doux `#6b5a52` |
| Fond, cartes, traits | `#f7f9fc`, `#ffffff`, `#e2e8f0` |
| Police | Montserrat ; Great Vibes pour le nom de la marque |
| Coins arrondis | 16 px |

Thème clair. Sur le téléphone, un écran par étape ; sur la tablette, la liste et la fiche côte à côte.

## Questions ouvertes

Chaque marque est posée par l'artisan.

| Question | Marque |
| --- | --- |
| Une mention « produit à éviter » est-elle une donnée de santé ? À vérifier à une source juridique. | **bloquante** pour V2 |
| La validation des maquettes avec la coiffeuse | peut attendre |
| Les données de la fiche, à confirmer avec elle | peut attendre |
| Le contenu de l'accueil | peut attendre |
| Faut-il suivre les contacts du téléphone quand une fiche change ? | peut attendre |
| Les fiches papier existantes : les reprendre, ou les garder à côté | peut attendre, avant V3 |
| Trois ans de conservation : à vérifier à la source | peut attendre, avant V3 |
| Quel agenda synchroniser | peut attendre, jusqu'à V4 |
| Gemini et le RGPD (#30) | peut attendre |
