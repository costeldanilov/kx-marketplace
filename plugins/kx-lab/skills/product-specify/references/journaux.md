# La fiche, le journal produit, les ADR et l'issue

Partagé par `product-specify` et les skills `issue-*`.

Chaque information vit à un seul endroit.

| | Fiche produit et journal produit | ADR (`docs/adr/`) | Issue |
| --- | --- | --- | --- |
| Question | Que fait le produit, pour qui, que ne fait-il pas ? | Comment le construit-on ? | Que fait ce geste, et comment sait-on qu'il est fini ? |
| Écrit par | `product-specify` | Le design, au plan ; accepté par l'artisan dans la PR | Les skills `issue-*` |
| Change quand | Le besoin change | La technique change | Le geste change |

## Les règles

1. **Choisir** : si l'utilisatrice peut comprendre une décision et y tenir, elle va au journal produit ; si seul un développeur peut en discuter, c'est un ADR ; si elle ne vaut que pour un geste, elle va dans l'issue.
2. **Le journal produit** vit dans le dossier du produit (`docs/produit/journal-des-decisions.md`). Une ligne par décision, numérotée et datée : ce qui change, pourquoi, et l'issue qui l'a déclenchée. Une décision ne se réécrit pas : une nouvelle l'amende.
3. **L'issue ne recopie rien** : elle renvoie à la fiche, au journal produit, aux ADR et aux maquettes par leur chemin, et n'écrit que ce qu'ils imposent à son geste, souvent comme critère. La fiche dit « les données restent sur l'appareil » ; la story dit « la recherche marche en mode avion », avec un test.
4. **Un écart avec la fiche ou le journal produit** (le geste n'y est pas, ou contredit « Ce qu'on ne fait pas ») est une question produit : `product-specify` d'abord, puis l'issue. La fiche ne change jamais en silence.
5. **Un écart avec un ADR accepté** ne se règle pas dans l'issue : voir [adr.md](adr.md).
6. **Un ADR qui découle d'une décision produit** la cite par son numéro. Un ADR qui découvre qu'une décision produit coûte trop cher ne la contourne pas : il le signale, et l'artisan amende d'abord le journal produit.
7. **Jamais la même décision à deux endroits.**
