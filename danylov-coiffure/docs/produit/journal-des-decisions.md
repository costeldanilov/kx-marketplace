# Le journal des décisions — D'AnyLovCoiffure

Le journal produit : ce que le produit choisit de faire, avec des mots que la coiffeuse peut comprendre. Une ligne par décision. Une décision ne se réécrit pas : une nouvelle l'amende. Le *comment* vit dans les [ADR](../../../docs/adr/README.md).

| N° | Date | Décision | Pourquoi | Source |
| --- | --- | --- | --- | --- |
| D1 | 2026-12-05 | On retrouve une cliente par une recherche, pas par la reconnaissance de l'appel. | non écrit à l'époque | #17 |
| D2 | 2026-12-05 | Une fiche naît d'un contact du téléphone, partagé ou choisi. | ne rien retaper | #17, #20 |
| D3 | 2026-12-05 | Les rendez-vous se saisissent dans l'application seule. | non écrit à l'époque | #17 |
| D4 | 2026-12-05 | L'historique ne porte pas de photos. | elles demandent leur propre décision RGPD | #17 |
| D5 | 2026-12-05 | Une fiche se supprime à la demande, avec tout son historique. | le droit à l'effacement | #17 |
| D6 | 2026-12-05 | Le téléphone et la tablette montrent les mêmes fiches. | le confort de travail sur la tablette | #17 |
| D7 | 2026-12-13 | Google Drive sort du produit. Les fiches vivent sur les deux appareils et sur un serveur tenu par l'artisan, en France. | un serveur est décidé ([ADR 0006](../../../docs/adr/0006-back-dotnet-azure.md)) ; une copie sur Drive serait une seconde copie à protéger et à effacer | amende #17 |
| D8 | 2026-12-13 | Le verrou par l'empreinte ou le visage est une règle du produit. Pas de vraies clientes avant lui. Les fiches sont chiffrées en trajet et sur le serveur ; sur l'appareil, Android protège. | la coiffeuse peut y tenir ; #17 promettait un chiffrement sur l'appareil que l'[ADR 0010](../../../docs/adr/0010-chiffrement.md) a écarté | amende #17 |
| D9 | 2026-12-13 | Les lots deviennent des versions : V1 les fiches, V2 les rendez-vous et l'historique, V3 le verrou et l'usage réel. V1 et V2 se montrent avec des clientes inventées. | des fiches seules n'apportent presque rien de plus que ses contacts ; l'historique d'abord | #17 |
| D10 | 2026-12-13 | V4 : les rendez-vous suivent l'agenda du téléphone. Le reste est « plus tard », sans numéro. La double saisie de V2 et V3 est une limite connue. | on ne numérote que ce qu'on voit assez pour le décrire | amende la fiche du départ |
| D11 | 2026-12-13 | Une fiche porte prénom, nom, numéro et adresse. Pas d'e-mail. Écrire à une cliente reste hors de l'application. | ne collecter que ce qui sert ; l'adresse sert à chaque visite | #17, #20 |
| D12 | 2026-12-13 | Conservation : trois ans après le dernier rendez-vous. Une fiche supprimée peut survivre quelques jours dans les sauvegardes du serveur. | c'est le prix du serveur ; mieux vaut le dire | amende #17 |
| D13 | 2026-12-13 | Deux modules : fiches-clientes et rendez-vous. Le verrou et les règles communes restent dans la vue du ciel. | un module « protection » ne porterait qu'un geste | réorganisation du dossier |
| D14 | 2026-12-13 | Les maquettes gardent quatre écarts connus ; la story fait foi. | redessiner est un autre travail, après le passage devant la coiffeuse | #19 à #21 |
| D15 | 2026-12-13 | À partir de V2, la fiche porte « Produits à éviter ». Les notes disent ce qu'il faut faire, pas ce que la cliente a eu. Un mot comme « allergie » déclenche un avertissement, sans bloquer. Aucune IA ne lit les notes. **[ADR 0014](../../../docs/adr/0014-donnees-de-sante.md) à revoir au design.** | un cas réel : une réaction après un changement de coloration ; la sécurité de la cliente passe avant | retour de la coiffeuse |
| D16 | 2026-12-13 | Un appareil perdu : elle retrouve sur un autre ce qui avait déjà rejoint le serveur. Ce qu'elle avait saisi sans réseau, juste avant, est perdu. | l'application marche sans réseau ([ADR 0009](../../../docs/adr/0009-hors-ligne-complet.md)) : ce qui n'est pas encore parti ne vit que sur l'appareil ; « retrouve tout » promettait trop | amende D7 ; relecture de la PR #33 |
