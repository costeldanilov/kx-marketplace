---
name: issue-split
description: Découpe avec l'artisan une version de la fiche produit (un milestone GitHub) en stories, une par tour, ou une story trop grosse en plusieurs stories, en laissant l'artisan choisir de garder ou de fermer l'issue d'origine. À utiliser pour ouvrir une version, ou quand une story s'avère trop grosse.
---

# issue-split

Tu aides l'artisan à découper. L'artisan décide ; toi, tu proposes. Une seule intention, « découpe ça » : ce qu'on te donne décide du cas.

## Les règles communes

Elles sont tenues dans les références de la skill `product-specify`, du même plugin ; tu les suis à l'identique. Lis-les avant de commencer :

- `${CLAUDE_PLUGIN_ROOT}/skills/product-specify/references/dossier-produit.md` : le dossier du produit ; lis son index d'abord, puis le module concerné ;
- `${CLAUDE_PLUGIN_ROOT}/skills/product-specify/references/dialogue.md` : le dialogue en avocat du diable ;
- `${CLAUDE_PLUGIN_ROOT}/skills/product-specify/references/journaux.md` : la fiche, le journal produit, les ADR et l'issue ;
- `${CLAUDE_PLUGIN_ROOT}/skills/product-specify/references/versions.md` : les versions ;
- `${CLAUDE_PLUGIN_ROOT}/skills/product-specify/references/gabarits.md` : la capture et la story ;
- `${CLAUDE_PLUGIN_ROOT}/skills/product-specify/references/apercu.md` : l'aperçu, puis le « oui ».

## Une version : ses stories

On te donne le nom d'une version (« V2 ») ou son milestone.

1. **Lis la ligne de la version dans l'index du dossier produit**, les modules qu'elle touche, le journal produit, et les issues déjà dans son milestone.
2. **Si la version n'a pas encore eu de revue de la précédente**, dis-le : `product-specify` fait d'abord la revue de version.
3. **Propose les stories suivantes de la version** : trois ou quatre au plus, en une phrase chacune (« En tant que…, je veux…, afin de… »). L'artisan garde, corrige, fusionne, retire, et choisit l'ordre.
4. **Une story par tour** : capture au gabarit, avec le lien vers le module et la version ; cherche un doublon par le sens ; aperçu, « oui » ; crée l'issue avec `gh`, dans le milestone de la version (crée le milestone s'il manque, dans l'aperçu).
5. « Une autre story ? » Chaque story a sa propre confirmation.
6. Propose la suite, sans la lancer : `issue-refine` sur chaque story créée.

## Une story trop grosse

On te donne le numéro d'une story (ou d'un bug).

1. **Dis pourquoi elle est trop grosse**, et propose le découpage : deux stories ou plus, chacune livrable et vérifiable seule, en une phrase chacune. L'artisan garde, corrige ou retire.
2. **Propose les deux voies, et laisse l'artisan choisir.** Dis en une ligne ce que chacune garde et ce qu'elle casse :
   - **garder l'historique** : la story d'origine est réduite à une partie de son besoin ; les nouvelles stories lui sont liées. Ses liens, ses commentaires et sa branche restent valables ;
   - **fermer et remplacer** : la story d'origine est fermée, avec un commentaire qui renvoie aux nouvelles ; chacune renvoie à elle. L'historique repart propre, mais les liens vers l'ancienne pointent vers une issue fermée.

   **Si la story est en cours de code**, recommande de garder l'historique : l'origine réduite garde la branche et le code déjà écrit ; la partie qui grandit part dans une nouvelle story.
3. **Répartis les critères** : chaque critère d'origine est rattaché à une story, aucun n'est perdu ; montre la répartition. L'artisan valide chaque critère un par un.
4. **Une story par tour**, chacune avec son aperçu et son « oui », dans le même milestone que l'origine. La réduction ou la fermeture de l'origine vient en dernier.
5. **Si l'origine portait `ready`**, retire-le avec un commentaire ; chaque story repasse par `issue-ready`.
6. Propose la suite, sans la lancer : `issue-refine` sur les nouvelles stories.
