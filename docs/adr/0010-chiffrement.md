# 0010. Les fiches sont chiffrées en transit et dans Azure ; sur l'appareil, Android les protège

- **Date** : 2026-12-09
- **Statut** : accepté
- **Portée** : D'AnyLovCoiffure
- **Proposé par** : Claude (claude-opus-5-5) pendant le design technique (#17, PR #28) ; revu le 2026-12-09
- **Décidé par** : l'artisan, le 2026-12-09

## Contexte

Une fiche de cliente porte des données personnelles : nom, téléphone, adresse. Elles circulent entre deux appareils et l'API, sont stockées dans Azure (ADR 0006 et 0007), et restent sur les appareils pour le hors-ligne (ADR 0009). Un anti-objectif du design : une donnée de cliente qui sort du contrôle de l'artisan.

Le design technique prévoyait aussi de chiffrer chaque fiche sur l'appareil, avec une clé WebCrypto non exportable rangée dans IndexedDB. En le relisant, ce chiffrement s'est révélé presque sans effet : « non exportable » empêche seulement le JavaScript de lire la clé, et Chrome l'enregistre sur le disque, à côté des fiches.

## Décision

- **En transit** : HTTPS partout.
- **Dans Azure** : le chiffrement transparent d'Azure SQL (TDE), actif par défaut. Il protège les disques et les sauvegardes, pas les données lues par une connexion autorisée.
- **Sur l'appareil** : pas de chiffrement propre à l'application au lot 1. La base locale s'appuie sur la protection d'Android : le stockage chiffré, lié au code de déverrouillage, et l'espace privé de chaque application.
- **À la déconnexion** : la base locale est effacée. S'il reste des modifications non synchronisées, l'application le dit et propose de synchroniser d'abord.

## Options écartées

- **Chiffrer chaque fiche avec une clé stockée sur l'appareil** (AES-GCM, clé WebCrypto non exportable dans IndexedDB) : la clé est sur le disque, à côté des fiches. Elle n'ajoute rien à Android contre un appareil volé et verrouillé, ni contre une autre application, ni contre quelqu'un qui tient l'appareil déverrouillé. Elle coûte du code, des tests, et le déchiffrement de chaque fiche à la recherche.
- **Chiffrement champ par champ dans la base (Always Encrypted)** : il empêcherait les contrôles d'unicité et les recherches côté serveur.

## Conséquences

- Un appareil déverrouillé, l'application ouverte, montre les fiches. Cette protection-là viendra du verrou de l'application (ADR à proposer, lot 3).
- Une vraie clé de chiffrement locale, qui ne reste jamais sur le disque, pourra venir de l'empreinte (extension PRF de WebAuthn). C'est une option de l'ADR du verrou.
- Effacer les données du site dans Chrome perd ce qui n'était pas synchronisé. Le reste revient d'Azure à la reconnexion.
- Une déconnexion avant synchronisation peut perdre des modifications : d'où l'avertissement.
- Les données de santé (une allergie, par exemple) demanderont peut-être plus : ADR à proposer avant le lot 2.
- Le design technique doit être corrigé : sa section « Chiffrement » décrit encore la clé sur l'appareil.
