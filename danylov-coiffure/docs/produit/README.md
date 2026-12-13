# D'AnyLovCoiffure — le dossier du produit

> L'application d'une coiffeuse à domicile, construite dans le lab.
> Toutes les données du lab sont inventées.

**À lire d'abord** : cet index, puis le module concerné, et rien d'autre si ce n'est pas utile.

- [La vue du ciel](vue-du-ciel.md) : pour qui, le problème, ce qu'on ne fait pas, les règles qui valent partout.
- [Le journal des décisions](journal-des-decisions.md) : ce que le produit a choisi, et pourquoi.
- Le *comment* : le [design technique](../design-technique.md) et les [ADR](../../../docs/adr/README.md).

## Les modules

| Module | En une ligne | Statut |
| --- | --- | --- |
| [fiches-clientes](modules/fiches-clientes/spec.md) | Retrouver une cliente, créer sa fiche, la tenir à jour, la supprimer | V1 : stories écrites, pas encore codées |
| [rendez-vous](modules/rendez-vous/spec.md) | Noter un rendez-vous, voir le prochain, relire l'historique ; puis suivre l'agenda du téléphone | V2 : à découper |

## Les versions

- **V1 : retrouver et tenir les fiches de ses clientes.** Module fiches-clientes. Montrée à la coiffeuse avec des clientes inventées.
- **V2 : noter ses rendez-vous et relire l'historique d'une cliente.** Module rendez-vous. Montrée avec des clientes inventées.
- **V3 : le verrou ; elle commence à s'en servir avec ses vraies clientes.** Règles de la [vue du ciel](vue-du-ciel.md#sécurité).
- **V4 : ses rendez-vous suivent l'agenda de son téléphone.** Module rendez-vous.

Les anciens « lots » de l'épic #17 sont devenus des versions : lot 1 = V1, lot 2 = V2, lot 3 = V3. Les ADR et le design technique écrits avant parlent encore de lots.

## Les maquettes

- [Liste des fiches](artefacts/maquettes/liste-des-fiches.html) (téléphone)
- [Fiche cliente](artefacts/maquettes/fiche-cliente.html) (téléphone)
- [Liste et fiche sur un seul écran](artefacts/maquettes/tablette-liste-et-fiche.html) (tablette)

**Écarts connus.** Les maquettes sont approximatives et pas encore validées par la coiffeuse. En cas de doute, la story fait foi.

| Maquette | Ce qu'elle montre | Ce qui fait foi |
| --- | --- | --- |
| Liste téléphone | bouton « Partager un contact » | « Créer une fiche » |
| Liste téléphone | pas de lettres en séparateur | une lettre en séparateur |
| Fiche téléphone, tablette | pas d'action « Supprimer » | « Appeler », « Modifier », « Supprimer » |
| Fiche téléphone | pas d'adresse | l'adresse affichée |
