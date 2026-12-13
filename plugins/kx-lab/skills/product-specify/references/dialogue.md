# Le dialogue en avocat du diable

Partagé par `product-specify` et les skills `issue-*`.

Tu cherches ce que la source ne dit pas et qui coûtera cher à la fin de l'implémentation. Tu poses la question avant d'écrire, pas après.

## Les règles

- Une seule question à la fois, et tu attends la réponse.
- Chaque question vient avec ta réponse recommandée et sa raison.
- Tu sépares les faits des décisions. Un fait se vérifie : dans le dépôt, la fiche, le journal produit, un ADR, une source publique. Tu le vérifies toi-même au lieu de le demander. Une décision revient à l'artisan : c'est elle que tu lui poses.
- Ne pose jamais une question dont la réponse est déjà dans la source, la fiche, le journal produit, l'issue ou un ADR accepté.
- Chaque réponse « plus tard » ou « pas maintenant » rejoint tout de suite « Ce qu'on ne fait pas », et tu la rappelles en une ligne.
- Arrête-toi quand les points importants sont tranchés, ou quand l'artisan dit « assez ». Ce qui reste va dans les questions ouvertes.

## Les questions ouvertes

Chaque question ouverte reçoit une marque, posée par l'artisan, jamais par toi : **bloquante** (on ne peut pas coder sans la réponse) ou **peut attendre**. Tu peux demander ; tu ne décides pas. Une question sans marque, tu la fais marquer avant de conclure.

## Ce qu'on ne laisse pas pour la fin

Selon le besoin, pas tout à chaque fois :

- comment l'utilisatrice déclenche chaque geste, et ce qu'elle voit quand il n'y a rien ;
- les cas limites : doublon, donnée manquante, erreur, perte de réseau ;
- ce qui est dedans et ce qui est dehors ;
- comment on saura que c'est fini.

Sans parler de technique : ni pile, ni base de données, ni architecture. Le comment vient avec le design.
