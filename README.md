# kx-lab — le lab du carnet de l'artisan

> Les agents codent ; les humains les aident, et décident.

Ce dépôt est un lab. Il sert de support au [carnet de l'artisan](docs/journal/README.md) : j'y partage mon expérience du développement avec des agents d'IA et Claude Code, un épisode à la fois, avec ce qui a marché et ce qui n'a pas marché.

*English summary: a lab that supports the craftsman's logbook: experiments with Claude Code and AI agents, shared one episode at a time. Humans approve every merge.*

**[Ce qu'est le lab](docs/fr/lab.md)**. Ce qu'on y partage, la règle de base, et comment on avance.

**[Préparer son environnement](docs/fr/preparer-son-environnement.md)**. Le poste, le tracker GitHub, claude.ai, le CLAUDE.md et le dépôt local, pour travailler dans le lab avec les mêmes outils.

**L'application fil rouge, D'AnyLovCoiffure**, sert de terrain aux essais : les fiches clientes d'une coiffeuse à domicile, avec des données inventées. Voir son [dossier produit](danylov-coiffure/docs/produit/README.md).

> **État : 0.3.0.** Le plugin `kx-lab` contient cinq skills : `product-specify`, `issue-create`, `issue-refine`, `issue-split` et `issue-ready` ; il se remplit au fil des épisodes.

## La règle de base

- L'agent écrit ; un humain relit, approuve et fusionne. Tant que le lab n'a qu'un mainteneur, c'est lui qui approuve, y compris ce qu'il a écrit lui-même.
- Seul un humain approuve une PR, fusionne, livre et déploie.
- Aucun agent ne fusionne, ne pose de tag, ne déploie, ni n'écrit en production.

## Installer

```bash
claude plugin marketplace add costeldanilov/kx-marketplace
claude plugin install kx-lab@kx-marketplace
```

Le plugin ne contient rien de propre à un projet ou à une entreprise.

## Contribuer

Lisez [CONTRIBUTING.md](CONTRIBUTING.md). Chaque commit porte une ligne `Signed-off-by` (DCO).

## Le carnet de l'artisan

Le [journal de bord](docs/journal/README.md) du lab : agents, contexte, harnais, sécurité, ce qui a marché et ce qui n'a pas marché, avec une preuve dans ce dépôt pour chaque affirmation.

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
