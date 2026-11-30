# Le plan de kx

*English summary: what kx is, which plugins are open in this repository, and the order in which they are built. Each epic gets a written spec, published here before the code; the code then arrives ticket by ticket.*

## Ce qu'est kx

kx est l'atelier d'un artisan du logiciel : une caisse à outils pour Claude Code qui encadre le cycle d'un ticket, de sa spécification jusqu'à la release et au déploiement. Le développeur est le pilote, l'IA son copilote. Les agents exécutent, l'humain décide.

La règle de base ne change jamais :

- l'auteur, le relecteur et l'approbateur sont toujours trois rôles distincts ;
- seul un humain approuve une PR, passe un ticket à Ready ou à Done, lance la release et le déploiement ;
- aucun agent ne fusionne, ne pose de tag, ne déploie au-delà de `dev`, ni n'écrit en production ;
- les décisions de blocage sont déterministes : aucun modèle ne décide seul d'un blocage ou d'un passage.

## Les plugins ouverts

| Plugin | Rôle |
| --- | --- |
| `kx-core` | Le socle : profil du dépôt, bundle de connaissances (OKF), dossier du ticket, scripts déterministes, cadre d'evals |
| `kx-factory` | L'atelier : les gestes du cycle du ticket, en étapes gardées (spécifier, planifier, coder, relire, vérifier, livrer) |
| `kx-github` | L'expert GitHub : la forge et le tracker, lus et écrits par un contrat commun |
| `kx-kit-<stack>` | Les kits de stack : commandes, prérequis, règles et gabarits d'une technologie |

L'expert Azure DevOps et les modules `kx-compliance`, `kx-guild` et `kx-observability` ne sont pas publiés à ce stade. Ils ne sont pas dans ce dépôt.

## L'ordre de réalisation

1. **`kx-core`**, le socle dont tous les autres dépendent.
2. **`kx-factory`**, les gestes du cycle du ticket, posés sur le socle.
3. **`kx-github`**, l'expert de la forge, validé sur ce dépôt lui-même.
4. **Les kits de stack**, un par technologie.

## Comment on avance

- **On part de zéro.** Aucun skill n'est écrit au départ, et l'agent n'a aucun contexte sur ce dépôt. Le code arrive commit par commit, ticket par ticket.
- **Une spec par épic, publiée avant le code.** Chaque épic a sa spec dans `docs/specs/`, avec des critères d'acceptation vérifiables. Elle est découpée en tickets, puis réalisée par des PR que l'humain approuve.
- **kx se construit avec lui-même.** Les plugins du dépôt sont chargés pendant leur propre développement, et chaque skill sert à écrire la suivante.
- **Le journal raconte le chemin.** Le [carnet de l'artisan](../journal/README.md) dit ce qui a marché et ce qui n'a pas marché, avec une preuve dans ce dépôt pour chaque affirmation.
