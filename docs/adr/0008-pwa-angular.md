# 0008. L'application est une PWA Angular, validée par un essai jetable

- **Date** : 2026-12-07
- **Statut** : accepté
- **Portée** : D'AnyLovCoiffure
- **Proposé par** : Claude (claude-opus-5-5) pendant le design technique (#17, PR #28)
- **Décidé par** : l'artisan, le 2026-12-07 ; confirmé le 2026-12-09

## Contexte

La coiffeuse utilise un téléphone (Pixel 8a) et une tablette (Pixel Tablet), tous deux sous Android. L'artisan connaît Angular. L'application doit s'installer sur les deux appareils, choisir un contact, recevoir un contact partagé, et marcher hors ligne. Un jour, Gemini pourra s'en servir.

## Décision

- Une application web installable (PWA) en Angular 22 : service worker Angular et manifeste.
- Elle est servie par Azure Static Web Apps, sur l'offre gratuite.
- Un contact se choisit par l'API Contact Picker de Chrome Android. Un contact partagé (vCard) arrive par la cible de partage du manifeste. L'appel passe par un lien `tel:`.
- Avant les stories du lot 1, un essai jetable vérifie sur les deux appareils : l'installation depuis Chrome, le choix d'un contact, la réception d'un contact partagé, la connexion d'une invitée Google avec l'empreinte, et une écriture hors ligne suivie de sa synchronisation. Si un point échoue, cet ADR est rouvert avant de coder les stories.

## Options écartées

- **Application empaquetée (Capacitor)** : un accès natif, et les AppFunctions d'Android pour Gemini plus tard. Mais il faut un projet Android, une signature et un APK à chaque version. Écartée pour la première version : Capacitor pourra empaqueter la même application plus tard.

## Conséquences

- Une mise à jour arrive sur les appareils à chaque déploiement, sans boutique ni APK.
- Pas d'AppFunctions Android : Gemini passera par le futur serveur MCP (ADR 0006).
- Contact Picker et la cible de partage n'existent que dans Chrome sous Android : l'application vise ces deux appareils, pas un navigateur quelconque.
- Si Capacitor devient nécessaire, un nouvel ADR remplace celui-ci.
