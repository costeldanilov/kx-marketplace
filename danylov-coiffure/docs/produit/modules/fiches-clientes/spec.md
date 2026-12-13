# Les fiches clientes

Retrouver une cliente, créer sa fiche, la tenir à jour, la supprimer.

## Les cas d'usage

- Une cliente appelle : la coiffeuse tape son nom ou son numéro, et ouvre la fiche d'une main.
- Une nouvelle cliente : elle partage le contact depuis son téléphone, ou le choisit depuis l'application.
- Un numéro ou une adresse change : elle corrige la fiche.
- Une cliente demande l'effacement : elle supprime la fiche et tout son historique.

## Ce que chaque version lui apporte

- **V1** : la liste et la recherche ; la création depuis un contact ; le détail, l'appel et la modification ; la suppression. Sur le téléphone et la tablette, avec ou sans réseau.
- **V2** : la fiche montre aussi le prochain rendez-vous, « À retenir » et l'historique (module [rendez-vous](../rendez-vous/spec.md)).

## Ce qu'il ne fait pas

- La saisie d'une fiche à la main, sans contact.
- L'import en masse des contacts ou du fichier Excel.
- Les autres champs du contact : e-mail, anniversaire.
- Suivre le contact du téléphone quand la fiche change (question ouverte).
- La corbeille : une suppression est définitive.

## Maquettes

- [Liste des fiches](../../artefacts/maquettes/liste-des-fiches.html)
- [Fiche cliente](../../artefacts/maquettes/fiche-cliente.html)
- [Tablette](../../artefacts/maquettes/tablette-liste-et-fiche.html)

Voir les écarts connus dans l'[index](../../README.md#les-maquettes).
