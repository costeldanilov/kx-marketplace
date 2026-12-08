# Design technique — D'AnyLovCoiffure, première version

> Décidé avec l'artisan le 2026-12-07, avant le lot 1 de l'épic #17. Données du lab inventées.

## Pourquoi ce document

L'épic #17 dit quoi et pourquoi ; ce document dit comment. Il sert à planifier le lot 1 (#19 à #22) sans revenir vers l'artisan à chaque choix. Il remplace la section « Choix techniques » de la [fiche produit](fiche-produit.md) là où elle diffère.

## Intention

Une seule utilisatrice, la coiffeuse, retrouve et tient à jour les fiches de ses clientes sur son téléphone (Pixel 8a) et sa tablette (Pixel Tablet). Les deux appareils montrent les mêmes fiches. L'application marche aussi sans réseau : c'est rare chez elle, mais c'est un exercice voulu par le lab.

## Objectifs, non-objectifs, anti-objectifs

- **Objectifs** : les stories #19 à #22 sur les deux appareils, en ligne comme hors ligne ; les mêmes fiches sur le téléphone et la tablette ; des données personnelles protégées de bout en bout.
- **Non-objectifs (première version)** : le serveur MCP pour Gemini ; l'application Android empaquetée ; la synchronisation avec les contacts ou l'agenda du téléphone ; l'usage par plusieurs coiffeuses.
- **Anti-objectifs** : une donnée de cliente qui quitte l'Union européenne ou passe par un service qui n'est pas sous contrôle de l'artisan ; un secret ou un identifiant du tenant dans le dépôt public ; une fiche supprimée qui survit sur un appareil ou dans la base.

## Contraintes

- Front en Angular et TypeScript, back en .NET : la pile connue de l'artisan (fiche produit).
- Dépôt public : aucun nom de tenant, identifiant, secret ni donnée réelle. Les paramètres d'Azure vivent hors du dépôt.
- RGPD : la coiffeuse est responsable du traitement ; l'entreprise de l'artisan, qui héberge, est sous-traitante (contrat de l'article 28 à signer entre eux). Hébergement en région UE.
- Un humain livre : aucun déploiement automatique sans son geste.

## Approches considérées

### Back

| Approche | Pour | Contre | Décision |
|---|---|---|---|
| Pas de back, échange par Google Drive | Rien à héberger, rien chez un tiers | Le futur MCP Gemini exige un serveur ; un serveur ne peut lire le Drive chiffré sans la clé | Écartée |
| **Back .NET dans le tenant Azure de l'artisan, protégé par Entra ID** | Pile connue ; porte le futur MCP ; une seule source de vérité | Héberger et sécuriser ; rôle de sous-traitant | **Retenue par l'artisan** |

### Base de données

| Approche | Pour | Contre | Décision |
|---|---|---|---|
| **Azure SQL Database, serverless** | Données relationnelles (cliente, rendez-vous, prestations) ; contrôle du SQL ; pause automatique, coût minime | — | **Retenue** |
| Cosmos DB (NoSQL) | Une fiche = un document | Recherche sans accents et requêtes d'historique plus coûteuses à écrire | Écartée |

### Installation sur les appareils

| Approche | Pour | Contre | Décision |
|---|---|---|---|
| **Application web installable (PWA)** | Angular seul ; mises à jour à chaque déploiement ; ni boutique ni APK | Pas d'AppFunctions Android pour Gemini | **Retenue**, après un essai jetable sur les deux appareils |
| Application empaquetée (Capacitor) | Accès natif ; AppFunctions possibles plus tard | Projet Android, signature, APK à chaque version | Écartée pour la première version ; Capacitor peut empaqueter la même application plus tard |

### Données sur l'appareil

| Approche | Pour | Contre | Décision |
|---|---|---|---|
| Rien sur l'appareil | Rien à chiffrer ni à synchroniser | Inutilisable sans réseau | Écartée : l'exercice veut le hors ligne |
| Copie locale en lecture seule | Plus simple | Perd la file d'attente et les conflits, cœur de l'exercice | Écartée |
| **Hors ligne complet, dès le lot 1** | L'application marche pareil avec ou sans réseau | Une couche de synchronisation à construire | **Retenue par l'artisan** |

### Compte de la coiffeuse

| Approche | Décision |
|---|---|
| **Son compte Google, invitée (B2B) dans le tenant de l'artisan** | **Retenue** : aucun nouveau mot de passe ; l'empreinte marche déjà avec Google sur Android |
| Un compte membre du tenant | Écartée : un mot de passe de plus, et elle deviendrait membre de l'entreprise |
| Un tenant Entra External ID à part | Écartée : un second tenant à administrer pour une seule personne |

## Architecture

```
 Pixel 8a / Pixel Tablet                         Azure, France Central (tenant de l'artisan)
┌───────────────────────────────┐   HTTPS +    ┌──────────────────────┐    identité   ┌─────────────────────┐
│ PWA Angular                   │   jeton      │ API ASP.NET Core     │    managée    │ Azure SQL Database  │
│  écrans ── base locale ◄──┐   │   Entra ID   │ .NET 10              │ ────────────► │ serverless          │
│  (IndexedDB, chiffrée)    │   │ ───────────► │ Azure Container Apps │               │ collation           │
│        │                  │   │              │ (s'arrête au repos)  │               │ French_CI_AI        │
│        ▼                  │   │              └──────────────────────┘               └─────────────────────┘
│  file d'attente ─► synchro┘   │
└───────────────────────────────┘     PWA servie par Azure Static Web Apps ; secrets dans Key Vault
```

- **Front** : Angular 22, PWA (service worker Angular, manifeste). Mise en page propre au téléphone (un écran par étape) et à la tablette (liste et fiche côte à côte, au-delà d'une largeur seuil).
- **Back** : API web ASP.NET Core, .NET 10 (LTS jusqu'en novembre 2028), sur Azure Container Apps avec mise à l'échelle jusqu'à zéro.
- **Base** : Azure SQL Database serverless, chiffrée au repos (TDE, par défaut). L'API s'y connecte par son identité managée, sans mot de passe.
- **Hébergement de la PWA** : Azure Static Web Apps, offre gratuite.
- **Secrets** : Key Vault et configuration Azure. Aucun dans le dépôt.
- **Deux installations** : `lab`, avec des données inventées, et `reel`, séparée, pour l'usage de la coiffeuse. Le dépôt ne contient que du code et de l'infrastructure paramétrée ; les valeurs propres à chaque installation restent hors du dépôt.

## Identité et accès

- La coiffeuse se connecte avec son compte Google, invitée dans le tenant. Le tenant fédère Google comme fournisseur d'identité.
- La PWA obtient un jeton par MSAL Angular ; l'API le valide (Microsoft.Identity.Web).
- **Seule la coiffeuse a accès** : l'application d'entreprise exige une attribution, et l'API exige le rôle `Coiffeuse`. Toute autre identité du tenant est refusée.
- La session MSAL vit en mémoire ou dans le stockage de session, pas dans le stockage local.
- **Ouvrir hors ligne** *(choix du concepteur)* : Entra ID ne peut rien vérifier sans réseau. Au lot 1, une fois que la coiffeuse s'est connectée sur un appareil, l'application s'ouvre sur la base locale sans redemander de connexion ; le jeton ne sert qu'à synchroniser. La protection repose alors sur le verrouillage de l'appareil.
- **Verrou et reverrouillage** (épic #17) : au lot 3, « la protection ». La piste est un verrou local par l'empreinte ou le visage (WebAuthn, authentificateur de l'appareil), qui marche hors ligne, et un reverrouillage après quelques minutes sans usage.

## Données du lot 1

Une seule table, `Cliente` :

| Colonne | Règle |
|---|---|
| `Id` | GUID créé par l'appareil, pour pouvoir créer hors ligne |
| `Prenom` | obligatoire |
| `Nom` | facultatif |
| `Telephone` | obligatoire, normalisé (chiffres seuls, format national) ; unique parmi les fiches non supprimées |
| `TelephoneAffiche` | tel que saisi ou reçu du contact |
| `Adresse` | facultative ; absente = « adresse à compléter » |
| `ModifieLe` | horodatage de la dernière modification |
| `Version` | `rowversion` SQL, pour détecter les conflits |
| `SupprimeLe` | renseigné à la suppression ; la ligne ne garde alors que `Id` et `SupprimeLe` (aucune donnée personnelle), et disparaît après 30 jours |

Les rendez-vous, prestations et produits viennent au lot 2.

## Hors ligne et synchronisation

- **Les écrans lisent et écrivent dans la base locale** (IndexedDB), jamais directement dans l'API.
- **Chaque modification entre dans une file d'attente** (création, modification, suppression), avec un identifiant d'opération pour que le renvoi soit sans effet en double.
- **Au retour du réseau**, la file part vers l'API dans l'ordre, puis l'appareil demande les changements faits ailleurs depuis son dernier passage (`/clientes/changements?depuis=…`), suppressions comprises.
- **Conflit : la dernière modification gagne.** L'appareil envoie la `Version` qu'il connaît. Si elle a changé sur le serveur, l'API applique quand même la modification et répond « écrasée ». L'application affiche alors « Cette fiche a été modifiée sur l'autre appareil ».
- **Doublon de numéro** : vérifié d'abord dans la base locale (#20, #21). Si deux appareils créent hors ligne la même cliente, l'API refuse la seconde création ; l'appareil la retire et ouvre la fiche existante.
- **Suppression (#22)** : retirée tout de suite de la base locale, envoyée par la file, puis retirée de l'autre appareil à sa synchronisation suivante.
- **Recherche (#19)** : faite sur la base locale. Le texte est normalisé (minuscules, sans accents, sans espaces) avant comparaison. La collation `French_CI_AI` sert aux contrôles du serveur (unicité, recherches futures).

## Chiffrement

- **En transit** : HTTPS partout.
- **Au repos, dans Azure** : chiffrement transparent d'Azure SQL (TDE), par défaut. Pas de chiffrement champ par champ (Always Encrypted) : il empêcherait les contrôles d'unicité et les recherches côté serveur.
- **Sur l'appareil** : chaque fiche est chiffrée (AES-GCM, WebCrypto) avec une clé non exportable, rangée dans IndexedDB. Cela protège contre une copie des fichiers du navigateur, pas contre une personne qui ouvre l'application sur un appareil déverrouillé ; cette protection-là vient du verrouillage de l'appareil et de la session Entra ID.
- **À la déconnexion** : la base locale et sa clé sont effacées. S'il reste des modifications non synchronisées, l'application le dit et propose de synchroniser d'abord.

## Contacts et appel

- **Choisir un contact** (#20) : API Contact Picker de Chrome Android (`navigator.contacts.select`), propriétés nom, téléphone et adresse.
- **Recevoir un contact partagé** (#20) : la PWA se déclare cible de partage pour les fichiers vCard (`share_target` du manifeste) ; le service worker reçoit le fichier et le passe à l'écran de création.
- **Appeler** (#21) : lien `tel:`.

## Essai jetable, en première tâche du lot 1

Avant les stories, une PWA minimale, déployée dans l'installation `lab`, vérifie sur le Pixel 8a et la Pixel Tablet :

1. l'installation depuis Chrome ;
2. le choix d'un contact par Contact Picker ;
3. la réception d'un contact partagé depuis l'application Contacts ;
4. la connexion d'une invitée Google par Entra ID, avec l'empreinte ;
5. une écriture hors ligne, puis sa synchronisation.

Si un point échoue, on revient à ce document avant de coder les stories. L'essai est jeté ensuite.

## Tests et vérification

- **Front** : tests unitaires Angular (normalisation, recherche, file d'attente, conflits) ; Playwright pour les parcours, avec Contact Picker simulé, et le mode hors ligne du navigateur.
- **Back** : xUnit, avec l'API lancée en mémoire et une base SQL de test.
- **Observation** : sur les deux Pixel pour les critères marqués « observation », et dans le navigateur avec l'émulation des deux tailles d'écran.

## Organisation du dépôt

```
danylov-coiffure/
  app/      PWA Angular
  api/      API ASP.NET Core et ses tests
  infra/    infrastructure Azure (Bicep), paramétrée, sans valeur propre à un tenant
  docs/     fiche produit, maquettes, ce document
```

Un `CLAUDE.md` propre à l'application arrive avec le plan du lot 1 (story #24).

## Construire et livrer *(choix du concepteur)*

- **CI** (GitHub Actions) : à chaque PR, construction et tests du front et de l'API.
- **Livraison** : un workflow lancé à la main (`workflow_dispatch`), avec un environnement GitHub qui demande l'approbation de l'artisan. Rien ne se déploie tout seul.
- **Infrastructure** : l'agent écrit le Bicep ; l'artisan crée les ressources dans son tenant, avec ses propres droits, et garde les paramètres de chaque installation hors du dépôt.
- **Compte de test du lab** : un compte Google inventé pour le lab, invité dans l'installation `lab`, jamais celui de la coiffeuse.

## Ce qui reste au constructeur

- Les noms de routes, de composants et de classes, l'organisation interne de l'API et du front.
- Le choix entre Entity Framework Core et un accès SQL plus direct, dans le style de l'artisan.
- La taille d'écran qui fait passer de la mise en page téléphone à la mise en page tablette.
- La durée de rétention des suppressions (30 jours proposés).

## Questions ouvertes

- **Données de santé** : une allergie à une coloration est une donnée de santé (RGPD, article 9). Les notes arrivent au lot 2 ; il faudra décider avant si l'application les accepte, et avec quelles précautions.
- **Un contact a plusieurs numéros** (#20) : lequel garder.
- **Le reverrouillage** : sa durée et son détail, au lot 3.
- **Le contrat de sous-traitance** entre la coiffeuse et l'entreprise de l'artisan : hors du code, mais avant l'usage réel.
- **L'épic #17 et la fiche produit** contredisent ce document (pas de serveur, échange par Google Drive) : à mettre à jour.
