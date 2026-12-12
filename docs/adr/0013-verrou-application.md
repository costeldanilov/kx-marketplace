# 0013. Un verrou local protège l'application ouverte sur un appareil déverrouillé

- **Date** : 2026-12-09
- **Statut** : proposé
- **Portée** : D'AnyLovCoiffure
- **Proposé par** : Claude (claude-opus-5-5), d'après le design technique (#17, PR #28) et les ADR 0010 et 0012
- **Décidé par** : en attente, avant le lot 3

## Contexte

L'application s'ouvre hors ligne sans redemander de connexion (ADR 0012). Sur un appareil déverrouillé, n'importe qui voit donc les fiches. Aucun usage réel n'est permis avant que ce trou soit fermé. L'épic #17 prévoit « la protection » au lot 3 : un verrou, et un reverrouillage après quelques minutes sans usage.

## Décision

- Un verrou local par l'empreinte ou le visage, via WebAuthn et l'authentificateur de l'appareil. Il marche sans réseau.
- Un reverrouillage après quelques minutes sans usage, et à chaque retour dans l'application.
- En option, une clé de chiffrement de la base locale obtenue de l'empreinte (extension PRF de WebAuthn). Elle ne reste jamais sur le disque, contrairement à la clé écartée dans l'ADR 0010.

## Options écartées

- **S'en remettre au verrouillage de l'appareil** : rien à construire, mais l'application reste ouverte à qui tient l'appareil déverrouillé.
- **Un code propre à l'application** : marche partout, mais c'est un secret de plus à retenir, et un code court se devine.
- **Une connexion Entra ID à chaque ouverture** : déjà écartée par l'ADR 0012, car elle casse le hors-ligne.

## Questions à trancher avant d'accepter

- La durée avant le reverrouillage.
- Que faire si l'empreinte échoue ou change : retomber sur le code de l'appareil, ou sur une connexion Entra ID.
- Le chiffrement par PRF : le prendre au lot 3, ou plus tard. Son support par Chrome sous Android, avec l'authentificateur des deux Pixel, est à vérifier, dans la documentation puis par un essai.
- Ce qui arrive à la base locale si la clé PRF est perdue (nouvel appareil, empreintes réinitialisées) : la resynchroniser depuis Azure.

## Conséquences

- La condition de l'ADR 0012 est levée : l'usage réel devient possible.
- Le verrou s'ajoute aux parcours de test (Playwright simule un authentificateur WebAuthn).
