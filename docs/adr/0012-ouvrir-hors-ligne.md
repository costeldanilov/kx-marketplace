# 0012. L'application s'ouvre hors ligne sans redemander de connexion

- **Date** : 2026-12-09
- **Statut** : accepté
- **Portée** : D'AnyLovCoiffure
- **Proposé par** : Claude (claude-opus-5-5) pendant le design technique (#17, PR #28), comme choix du concepteur ; vérifié le 2026-12-09
- **Décidé par** : l'artisan, le 2026-12-09

## Contexte

L'application marche hors ligne (ADR 0009), et la coiffeuse se connecte par Entra ID avec son compte Google (ADR 0011). Mais Entra ID ne peut rien vérifier sans réseau. Il faut décider ce qui protège l'ouverture de l'application quand le réseau manque.

## Décision

- Une fois la coiffeuse connectée sur un appareil, l'application s'ouvre sur la base locale, avec ou sans réseau, sans redemander de connexion.
- Le jeton Entra ID ne sert qu'à synchroniser.
- Jusqu'au verrou de l'application (lot 3), la protection repose sur le verrouillage de l'appareil.
- **Pas d'usage réel avant le verrou** : jusque-là, seule l'installation `lab` sert, avec des données inventées.

## Options écartées

- **Une connexion Entra ID à chaque ouverture** : elle protège un appareil déverrouillé, mais l'application ne s'ouvre plus sans réseau, contrairement à l'ADR 0009.
- **Le verrou local par l'empreinte dès le lot 1** : il protège sans réseau, mais alourdit le premier lot, qui ne porte que des données inventées.

## Conséquences

- Un appareil déverrouillé montre les fiches à qui l'ouvre. Le verrou du lot 3 (ADR à proposer) doit arriver avant l'usage réel.
- Le jeton de rafraîchissement d'une application web (SPA) dure 24 heures, sans glissement ni réglage possible. Après, MSAL doit refaire une connexion : en silence si une session Entra ID est active et que Chrome laisse passer le cookie, sinon par une fenêtre ou une redirection. La coiffeuse ne retape rien tant que ses sessions Entra ID et Google sont ouvertes : elle voit au plus un rechargement bref.
- La session MSAL vit en mémoire ou dans le stockage de session (ADR 0011). Ce stockage disparaît quand l'application est fermée : en pratique, chaque ouverture avec réseau demande ce rechargement avant de synchroniser. L'essai jetable (ADR 0008) doit le montrer sur les deux appareils. Si c'est gênant, le choix du stockage de la session est à revoir par un nouvel ADR.
- La synchronisation doit supporter un échec d'obtention du jeton : les modifications attendent dans la file, et l'application le dit.
