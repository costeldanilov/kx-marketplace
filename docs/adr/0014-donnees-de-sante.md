# 0014. Les notes d'une fiche n'accueillent pas de donnée de santé, sauf décision contraire

- **Date** : 2026-12-09
- **Statut** : proposé
- **Portée** : D'AnyLovCoiffure
- **Proposé par** : Claude (claude-opus-5-5), d'après les questions ouvertes du design technique (#17, PR #28)
- **Décidé par** : en attente, avant le lot 2

## Contexte

Au lot 2, une fiche reçoit des notes : rendez-vous, prestations, produits. Une coiffeuse y noterait volontiers « allergique à telle coloration ». Une telle mention est une donnée de santé : une catégorie particulière au sens du RGPD (article 9), interdite par principe, sauf exceptions comme le consentement explicite de la personne.

## Décision

- Les notes n'accueillent pas de donnée de santé. L'application le rappelle près du champ des notes.
- Pour la sécurité de la cliente, une mention neutre reste possible : « test de tolérance avant coloration », sans en dire la cause.

## Options écartées

- **Accepter les données de santé avec le consentement explicite de la cliente** : il faudrait recueillir ce consentement, le prouver, permettre de le retirer, et revoir la protection des données (chiffrement, accès, conservation). Beaucoup de poids pour une seule mention.
- **Ne rien dire** : la coiffeuse noterait des allergies sans le savoir, et la responsable du traitement, c'est elle.

## Questions à trancher avant d'accepter

- La mention neutre suffit-elle à la coiffeuse, dans son métier ?
- Si elle veut noter les allergies : le consentement explicite, et les mesures qui vont avec. Faut-il un hébergement certifié pour les données de santé (HDS) ? Il vise d'abord les données recueillies lors d'une activité de soin, ce qui n'est pas le cas d'un salon ; à vérifier auprès d'une source juridique, pas d'après cet ADR.
- Le registre des traitements de la coiffeuse et le contrat de sous-traitance (ADR 0006) doivent refléter le choix.

## Conséquences

- Le modèle des notes du lot 2 attend cet ADR.
- Si les données de santé sont acceptées, un nouvel ADR remplace celui-ci, et l'ADR 0010 (chiffrement) est à revoir.
