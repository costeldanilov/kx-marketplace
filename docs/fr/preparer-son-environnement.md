# Préparer son environnement

*English summary: how to set up a workstation to work in this lab with Claude Code: tools, GitHub tracker, claude.ai, CLAUDE.md and the local clone.*

Ce guide prépare un poste pour travailler dans le lab avec Claude Code. Chaque étape vient avec sa vérification. Ce que le dépôt fournit déjà est dit ; ce qui reste à faire de votre côté aussi.

## 1. Le poste

Installez les outils suivants. Les commandes sont données pour Windows (`winget`) et macOS (`brew`).

1. **Git**, version 2.36 ou plus récente.
   *Vérification* : `git --version`.
2. **Node.js** LTS (22 ou plus récent) : il fait tourner Claude Code, le serveur MCP de l'Angular CLI et Playwright.
   *Vérification* : `node --version`.
3. **GitHub CLI** : `winget install -e --id GitHub.cli` ou `brew install gh`.
   *Vérification* : `gh --version`.
4. **Claude Code** : suivez [la documentation d'installation](https://code.claude.com/docs/en/setup).
   *Vérification* : `claude --version`.
5. **Gitleaks**, pour le hook qui refuse les secrets : `winget install -e --id Gitleaks.Gitleaks` ou `brew install gitleaks`.
   *Vérification* : après réouverture du terminal, `gitleaks version`.
6. **Le serveur de langage TypeScript**, dont a besoin le plugin `typescript-lsp` : `npm install -g typescript-language-server typescript`.
   *Vérification* : `typescript-language-server --version`.

## 2. Le tracker GitHub

Le lab suit son travail dans les issues GitHub, en flux kanban : des stories, des bugs et des idées, sans épic. Une version, la prochaine chose que l'utilisatrice pourra utiliser, est un milestone GitHub. La skill `product-specify` tient la fiche produit avec vous ; les skills `issue-*` capturent les issues, les spécifient, les découpent et les passent en ready.

1. Connectez la GitHub CLI : `gh auth login`.
   *Vérification* : `gh auth status` affiche votre compte.
2. Dans votre propre dépôt, créez les étiquettes `story`, `bug`, `idea` et `ready` si elles manquent : `gh label create story`, `gh label create bug`, `gh label create idea` et `gh label create ready`. L'étiquette `ready` ne se pose que sur décision de l'artisan. Les milestones des versions sont créés par les skills, au moment voulu.
   *Vérification* : `gh label list` les affiche.
3. Le modèle d'issue **Story** (`.github/ISSUE_TEMPLATE/story.yml`) reprend les sections de la skill. Il est fourni par le dépôt.
   *Vérification* : **New issue** sur GitHub propose « Story ».
4. **La revue des PR par GitHub Copilot** (facultative, demande un abonnement Copilot) : dans le dépôt, **Settings → Rules → Rulesets → New branch ruleset**, ciblez la branche `main` et cochez **Automatically request Copilot code review**.
   *Vérification* : à la PR suivante, Copilot apparaît parmi les relecteurs.

Copilot relit ; il n'approuve pas. Comme toute relecture d'agent, ses remarques se vérifient avant d'être appliquées, et seul un humain approuve et fusionne.

## 3. claude.ai

Claude Code se connecte avec votre compte claude.ai (ou une clé d'API).

1. Au premier lancement de `claude`, connectez-vous avec votre compte.
   *Vérification* : `/status` dans Claude Code affiche le compte.
2. **Claude in Chrome** (facultatif) laisse l'agent ouvrir et observer l'application dans votre navigateur. Installez l'extension Claude depuis le Chrome Web Store et connectez-la au même compte claude.ai. Puis lancez `claude --chrome`, ou tapez `/chrome` dans une session.
   *Vérification* : `/chrome` indique que l'extension est connectée.

L'agent agit alors dans votre vrai navigateur, avec vos sessions ouvertes : ouvrez-lui un profil Chrome à part, sans vos comptes personnels.

## 4. Le CLAUDE.md

Claude Code lit deux fichiers d'instructions au démarrage :

- **`CLAUDE.md` à la racine du dépôt** : les règles du lab (données inventées, un humain approuve et fusionne, textes en français). Il est fourni et versionné ; ne le modifiez que par une PR.
- **`~/.claude/CLAUDE.md`**, sur votre poste : vos préférences personnelles, valables dans tous vos projets (langue de réponse, style). Il n'est pas versionné ; écrivez-le vous-même si vous en voulez un.

Gardez-les courts : une règle que l'agent ne peut pas vérifier ou qui se contredit coûte plus qu'elle ne rapporte.

*Vérification* : dans une session, `/memory` liste les fichiers chargés.

## 5. Le dépôt local

1. Clonez le dépôt : `gh repo clone costeldanilov/kx-marketplace`, puis entrez dans le dossier.
2. Choisissez l'adresse de vos commits pour ce dépôt : `git config user.email <votre adresse>`.
   *Vérification* : `git config user.email`.
3. Activez le hook anti-secrets : `git config core.hooksPath .githooks`. Sans Gitleaks installé, il refuse tout commit et dit comment l'installer.
   *Vérification* : `git config core.hooksPath` affiche `.githooks`. La CI refait le contrôle sur tout l'historique, car le hook se contourne par `--no-verify`.
4. Lancez `claude` à la racine du clone et faites confiance au dossier. Claude Code propose alors :
   - le marketplace officiel et les plugins déclarés dans `.claude/settings.json` : `superpowers`, `frontend-design`, `playwright`, `typescript-lsp`, `code-review` et `security-guidance` ;
   - le marketplace `kx-marketplace`, qui est le clone lui-même, et son plugin `kx-lab` ;
   - le serveur MCP `angular-cli`, déclaré dans `.mcp.json`.

   Acceptez-les.
   *Vérification* : `/plugin` liste les sept plugins du lab ; `/mcp` liste `angular-cli`.
5. Le plugin `kx-lab` vient du clone lui-même : rien à installer depuis GitHub.
   *Vérification* : `/kx-lab:product-specify`, `/kx-lab:issue-create`, `/kx-lab:issue-refine`, `/kx-lab:issue-split` et `/kx-lab:issue-ready` sont proposés dans la session.
   Après une modification d'une skill, `/reload-plugins` recharge les plugins sans quitter la session. `claude --plugin-dir plugins/kx-lab` lit aussi la copie de travail telle quelle.

Chaque commit porte une ligne `Signed-off-by` (`git commit -s`) : voir [CONTRIBUTING.md](../../CONTRIBUTING.md).
