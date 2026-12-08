# TP15 – Service GraphQL avec Spring Boot



## 1. Lancer le service

Le projet Maven `banque-service` utilise Spring Boot, Spring for GraphQL, Spring Data JPA et H2. Le projet cible Java 25. Pour démarrer le service sur le port 8082 configuré dans le projet, exécuter la commande suivante.


./mvnw spring-boot:run

Ouvrir [GraphiQL](http://localhost:8082/graphiql). La console H2 est disponible sur  /h2-console, avec l’URL JDBC jdbc:h2:mem:banque, l’utilisateur sa et un mot de passe vide. Pour les captures, le service a été lancé sur le port 8283 afin de disposer d’une base de test distincte.

## 2. Tester les comptes

### Créer et lister un compte

Je crée un compte `EPARGNE` avec un solde initial de 2 345,75. La mutation `saveCompte` renvoie son identifiant, que je réutilise pour la suite.

![Screenshot 2026-12-08 214100.png](../../../../../../Pictures/Screenshots/Screenshot%202026-12-08%20214100.png)


La requête `allComptes` affiche le compte, son solde, sa date de création et son type.

![img.png](img.png)

### Récupérer un compte par identifiant (id)
Je passe l’identifiant dans **Variables**. La requête `compteById` renvoie les champs demandés.

![img_1.png](img_1.png)

### Ajouter un nouveau compte

mutation permet de créer un nouveau compte dans la base de données.

![img_2.png](img_2.png)

### Calculer des statistiques sur les comptes

Les statistiques globales sur les soldes des comptes.

![img_3.png](img_3.png)

## 3. Tester les transactions

Un dépôt de 325,50 fait passer le solde à 2 671,25. Un retrait de 85,25 ramène ensuite le solde à 2 586,00.

![Dépôt et solde mis à jour](captures/05-depot.png)

![Retrait et nouveau solde](captures/06-retrait.png)

La requête `compteTransactions` retrouve les deux opérations du compte. `transactionStats` renvoie un dépôt total de 325,50 et un retrait total de 85,25.

![Historique du compte et statistiques des transactions](captures/07-historique-et-statistiques.png)

La requête `allTransactions` affiche les deux opérations avec le compte associé.

![Liste globale des transactions](captures/08-toutes-transactions.png)
