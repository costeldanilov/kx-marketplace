# Les décisions d'architecture (ADR)

Ce dossier consigne les décisions d'architecture du lab et de D'AnyLovCoiffure, une par fichier. C'est la source unique de ces décisions : l'agent qui code et les skills `product-specify` et `issue-*` les lisent avant d'agir. Les décisions de produit, elles, vivent dans le journal des décisions à côté de la fiche produit : un ADR dit comment on construit, le journal produit dit ce que fait le produit.

## Les règles

- **Un ADR ne se réécrit pas.** Si une décision change, un nouvel ADR la remplace. L'ancien passe au statut « remplacé par 000n », et chacun renvoie à l'autre.
- **Aucun ADR n'est « accepté » sans le « oui » de l'artisan.** Un ADR accepté porte « Décidé par » avec une date.
- **Une question encore ouverte** est un ADR au statut « proposé ». Il dit ce qui reste à trancher avant de l'accepter.
- **Un choix d'architecture nouveau ou modifié** passe par un ADR « proposé », validé par l'artisan, avant le code.
- **Données inventées uniquement** : aucune donnée réelle, aucun nom de tenant, aucun identifiant.

## Le modèle

Chaque ADR s'appelle `000n-sujet.md` et contient :

- un titre qui énonce la décision : `# 000n. …` ;
- la date, le statut (`proposé`, `accepté`, `remplacé par 000n`), la portée (`lab` ou `D'AnyLovCoiffure`), « Proposé par » et « Décidé par » ;
- les sections Contexte, Décision, Options écartées (avec leurs raisons) et Conséquences.

Un ADR « proposé » ajoute une section « Questions à trancher avant d'accepter ».

## Le lab

| ADR | Statut | Résumé |
|---|---|---|
| [0001](0001-depot-public-lab.md) | accepté | Le dépôt public est un lab, avec un seul plugin. |
| [0002](0002-termes-reserves-en-ci.md) | remplacé par 0016 | Les termes réservés à l'atelier privé sont bloqués en CI. |
| [0003](0003-gitleaks-poste-et-ci.md) | accepté | Gitleaks arrête les secrets, sur le poste et en CI. |
| [0004](0004-marketplace-kx-marketplace.md) | accepté | Le marketplace s'appelle kx-marketplace, et kx-lab se charge depuis le clone. |
| [0005](0005-caisse-a-outils-du-projet.md) | remplacé par 0015 | Le projet déclare ses plugins et son serveur MCP. |
| [0015](0015-caisse-a-outils-sans-serveur-mcp.md) | accepté | Le projet déclare ses plugins, et aucun serveur MCP tant qu'il ne sert pas. |
| [0016](0016-termes-reserves-et-dependabot.md) | accepté | Les termes réservés sont bloqués en CI ; Dependabot ne reçoit pas leur liste. |

## D'AnyLovCoiffure

| ADR | Statut | Résumé |
|---|---|---|
| [0006](0006-back-dotnet-azure.md) | accepté | Une API .NET 10 dans le tenant Azure de l'artisan, protégée par Entra ID. |
| [0007](0007-base-azure-sql-serverless.md) | accepté | Azure SQL Database serverless, sur l'offre gratuite ; PostgreSQL écarté pour son coût. |
| [0008](0008-pwa-angular.md) | accepté | Une PWA Angular, validée par un essai jetable sur les deux appareils. |
| [0009](0009-hors-ligne-complet.md) | accepté | Hors ligne complet sur IndexedDB ; en cas de conflit, la dernière modification gagne. |
| [0010](0010-chiffrement.md) | accepté | HTTPS et TDE ; sur l'appareil, Android protège la base locale. |
| [0011](0011-compte-google-invitee.md) | accepté | La coiffeuse se connecte avec son compte Google, invitée dans le tenant. |
| [0012](0012-ouvrir-hors-ligne.md) | accepté | L'application s'ouvre hors ligne sans reconnexion ; pas d'usage réel avant le verrou. |
| [0013](0013-verrou-application.md) | proposé | Un verrou par l'empreinte, et un reverrouillage, avant l'usage réel. |
| [0014](0014-donnees-de-sante.md) | proposé | Pas de donnée de santé dans les notes. |

## Vérifier l'index

Depuis ce dossier, cette commande compare les fichiers aux lignes de l'index. Elle n'affiche rien si les deux concordent :

```bash
diff <(ls 0*.md) <(grep -o '([0-9]\{4\}-[^)]*\.md)' README.md | tr -d '()' | sort)
```
