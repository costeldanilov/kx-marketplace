# 0011. La coiffeuse se connecte avec son compte Google, invitée dans le tenant

- **Date** : 2026-12-07
- **Statut** : accepté
- **Portée** : D'AnyLovCoiffure
- **Proposé par** : Claude (claude-opus-5-5) pendant le design technique (#17, PR #28) ; vérifié le 2026-12-09
- **Décidé par** : l'artisan, le 2026-12-07 ; confirmé le 2026-12-09

## Contexte

L'API est protégée par Entra ID, dans le tenant de l'artisan (ADR 0006). La coiffeuse n'est pas membre de l'entreprise de l'artisan. Elle a déjà un compte Gmail sur ses deux appareils, et ne veut pas d'un mot de passe de plus.

## Décision

- La coiffeuse est invitée (B2B) dans le tenant de l'artisan, avec son adresse Gmail.
- Le tenant fédère Google comme fournisseur d'identité : elle se connecte avec son compte Google, comme elle le fait déjà sur Android.
- La PWA obtient un jeton par MSAL Angular, dans Chrome. L'API le valide (Microsoft.Identity.Web).
- Seule la coiffeuse a accès : l'application d'entreprise exige une attribution, et l'API exige le rôle `Coiffeuse`. Toute autre identité du tenant est refusée.
- La session MSAL vit en mémoire ou dans le stockage de session, pas dans le stockage local.
- Le lab utilise un compte Google inventé, invité dans l'installation `lab`, jamais celui de la coiffeuse.

## Options écartées

- **Un compte membre du tenant** : un mot de passe de plus, et elle deviendrait membre de l'entreprise de l'artisan.
- **Un tenant Entra External ID à part** : un second tenant à administrer pour une seule personne.

## Conséquences

- La fédération Google d'Entra ne vaut que pour les comptes Gmail. Un compte Google Workspace demanderait une fédération SAML.
- Google refuse la connexion dans une vue web intégrée. La PWA tourne dans Chrome : la connexion passe par le navigateur, ce qui convient. Une application empaquetée (ADR 0008) devra garder ce point.
- Si Google n'est pas disponible, Entra peut envoyer un code à usage unique par courriel.
- Une invitée qui se connecte compte comme utilisatrice active mensuelle d'External ID. Une seule personne reste dans la part gratuite (à vérifier sur la page de prix d'External ID).
- L'ouverture de l'application hors ligne, sans Entra ID, est traitée à part (ADR 0012).
