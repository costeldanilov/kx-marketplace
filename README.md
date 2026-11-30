# kx — atelier logiciel agentique pour Claude Code

> Les agents exécutent. L'humain décide.

`kx` est une marketplace de plugins Claude Code. Elle outille le cycle de vie d'un ticket, de sa création jusqu'à la release et au déploiement, avec des agents, des portes déterministes et une approbation humaine à chaque étape qui compte.

*English summary: `kx` is a Claude Code plugin marketplace for an agentic software workshop: a craftsman's toolbox. Agents do the work; humans approve every merge, release and deployment.*

## Découvrir en 10 minutes

**[La présentation : du ticket au déploiement](docs/presentation/index.md)**. Qui fait quoi, un vrai ticket suivi de bout en bout, les contrôles automatiques, la conformité, et pourquoi l'humain garde la décision.

**[Le plan](docs/fr/plan.md)**. Les plugins ouverts, l'ordre de réalisation, et comment on avance : une spec par épic, publiée avant le code.

> **État : 0.1.0, en construction.** Les plugins sont des squelettes. Ne les utilisez pas encore sur un dépôt de production.

## La règle de base

- L'auteur, le relecteur et l'approbateur sont toujours trois rôles distincts.
- Seul un humain approuve une PR, passe un ticket à Ready ou à Done, lance la release et le déploiement.
- Aucun agent ne fusionne, ne pose de tag, ne déploie au-delà de `dev`, ni n'écrit en production.

## Les plugins de ce dépôt

| Plugin | Rôle | Licence |
| --- | --- | --- |
| `kx-core` | Socle : profil du dépôt, bundle OKF, journal du ticket, scripts déterministes | Apache-2.0 |
| `kx-factory` | Flux d'étapes gardées : spécifier, planifier, coder, relire, vérifier | Apache-2.0 |
| `kx-kit-netfx` | Kit de stack .NET Framework | Apache-2.0 |
| `kx-kit-netfx-nuget` | Kit pour les bibliothèques NuGet .NET Framework | Apache-2.0 |
| `kx-kit-netfx-microservice` | Kit pour les microservices .NET Framework | Apache-2.0 |

L'expert GitHub (`kx-github`) arrive ensuite, en open source. L'expert Azure DevOps (`kx-azure-devops`) et les modules `kx-compliance`, `kx-guild` et `kx-observability` ne sont pas publiés à ce stade. Ils ne sont pas dans ce dépôt.

## Installer

```bash
claude plugin marketplace add costeldanilov/kx-marketplace
claude plugin install kx-core@kymexia
claude plugin install kx-factory@kymexia
```

Le plugin ne contient rien de propre à un projet. Tout le contexte du dépôt cible vient de son bundle de connaissances et de la configuration du plugin.

## Contribuer

Lisez [CONTRIBUTING.md](CONTRIBUTING.md). Chaque commit porte une ligne `Signed-off-by` (DCO).

## Le carnet de l'artisan

Le [journal de bord](docs/journal/README.md) de la construction de kx : agents, contexte, harnais, sécurité, ce qui a marché et ce qui n'a pas marché, avec une preuve dans ce dépôt pour chaque affirmation.

Dernier épisode : [Épisode 1. La genèse : retour au jeu, avec l'IA en copilote](docs/journal/2026/2026-11-29-la-genese.md).

## Dans la communauté

D'autres développeurs partagent en open source leur travail sur Claude Code. Nous vous invitons à aller le découvrir, par exemple :

- [Florian Bruniaux](https://github.com/FlorianBruniaux) : un guide complet de Claude Code, un marketplace de plugins et un tableau de bord des sessions.

Ces travaux sont cités pour la communauté, pas repris : ce dépôt n'en contient aucune copie, et n'en accepte pas (voir [CONTRIBUTING.md](CONTRIBUTING.md)).

## Sécurité

Ne signalez pas une faille dans une issue publique. Lisez [SECURITY.md](SECURITY.md).

## Licence et marques

Le code est sous licence [Apache-2.0](LICENSE). Voir aussi [NOTICE](NOTICE).

La licence ne donne aucun droit sur les noms « kx » et « KymexIA ». Lisez [TRADEMARKS.md](TRADEMARKS.md).

Claude et Claude Code sont des marques d'Anthropic. Ce projet n'est ni affilié à Anthropic, ni approuvé par Anthropic.
