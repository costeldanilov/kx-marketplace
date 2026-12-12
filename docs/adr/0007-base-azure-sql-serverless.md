# 0007. La base est Azure SQL Database, en serverless, sur l'offre gratuite

- **Date** : 2026-12-07
- **Statut** : accepté
- **Portée** : D'AnyLovCoiffure
- **Proposé par** : Claude (claude-opus-5-5) pendant le design technique (#17, PR #28) ; comparé à PostgreSQL le 2026-12-09
- **Décidé par** : l'artisan, le 2026-12-09, après la comparaison avec PostgreSQL

## Contexte

Le back (ADR 0006) a besoin d'une base. Les données sont relationnelles : une cliente, ses rendez-vous, ses prestations. La recherche doit ignorer les accents et la casse. Une seule utilisatrice s'en sert, et deux installations existent (`lab` et `reel`) : le coût doit rester minime.

## Décision

- Azure SQL Database, offre serverless, qui se met en pause au repos.
- Chaque installation utilise l'offre gratuite : chaque mois, 100 000 vCore-secondes, 32 Go de données et 32 Go de sauvegardes par base, sans limite de durée.
- Le délai avant la pause est réglé au minimum, et le calcul au plus bas (0,5 vCore).
- Collation `French_CI_AI`, pour les contrôles sans accents ni casse.
- Chiffrée au repos (TDE, par défaut).
- L'API s'y connecte par son identité managée, sans mot de passe.

## Options écartées

- **Cosmos DB (NoSQL)** : une fiche y serait un document. Mais les données sont relationnelles, et la recherche sans accents et les requêtes d'historique y sont plus coûteuses à écrire. Le coût ne le départage pas : Cosmos a lui aussi une offre gratuite à vie (1 000 RU/s et 25 Go, avec SLA), mais un seul compte gratuit par abonnement, pour deux installations.
- **Azure Database for PostgreSQL, Flexible Server** : un moteur libre et portable, bien servi en .NET par Npgsql. Mais son plus petit serveur (B1ms) tourne en continu : environ 15 à 20 € par mois et par installation, contre 0 € ici. Son offre gratuite ne dure que 12 mois. Il ne se met pas en pause seul.
- **Azure SQL Managed Instance** : plusieurs centaines d'euros par mois, hors de proportion pour une seule utilisatrice.

## Conséquences

- La base consomme l'offre dès qu'elle est réveillée, même sans requête, jusqu'à la pause. Au minimum, l'offre couvre environ 55 heures éveillées par mois. La synchronisation doit regrouper ses appels et ne garder aucune connexion ouverte.
- À la limite de l'offre, chaque installation choisit : la pause jusqu'au mois suivant, ou le dépassement facturé. Le choix se fait au déploiement, et une alerte prévient avant la limite.
- L'offre gratuite n'a pas de SLA.
- Le premier appel après une pause attend le réveil de la base. L'application hors ligne le masque : elle synchronise en arrière-plan.
- Le schéma évolue par migrations, versionnées dans le dépôt.
