# Définition

"Un **cahier des charges** est un document qui décrit **les besoins, les objectifs et les contraintes d’un projet**. Il précise **ce que le système doit faire**, **dans quelles conditions** et **comment on vérifiera que le résultat est conforme**.

Il sert de **référence commune** entre le client, les utilisateurs et les personnes chargées de réaliser le projet." (*source : chatGPT*)

# Elaboration
Le cahier des charges est un document qui doit être établi en <u>collaboration entre les différentes parties prenantes</u>.  Typiquement : entre le **client** et l'**équipe technique** en charge de la réalisation (mais également : les utilisateurs, l'équipe juridique,... Mais cela est hors du cadre de ce cours).

Cette collaboration, souvent sous-estimée, est essentielle; car elle engage les différentes parties.

![](attachments/gestion-projet-informatique.jpg)

## Lignes directrices :
### 1. Présentation du projet
Description du contexte dans lequel il s'inscrit : présentation du domaine d'activité du client.
Identification de certains besoins / problématiques.
### 2. Délimitation du périmètre du projet
Description de l'objectif poursuivi ! Parmi les besoins identifiés; lesquels va-t'on prendre en charge.
Qu'est-ce que notre système va permettre de faire ?

**Attn** : il est important de décrire précisément ce que va faire le projet; mais également de bien identifier ce qu'il ne fera pas (Par exemple : si notre projet est de fournir un système de prise de commandes pour une boulangerie; les clients sont-il autorisés à passer commande ?)
### 3. Identification des acteurs
Quelles sont les personnes qui vont utiliser le système ET quelles actions peuvent-elles réaliser ?
Exemple : 

| Acteur         | Description                                                                        |
| -------------- | ---------------------------------------------------------------------------------- |
| Administrateur | Ajouter des clients<br>Modifier la fiche d'un client.                              |
| Boulanger      | Ajouter / Supprimer des produits<br>Adapter les quantités de produits disponibles. |
| Vendeur        | Enregistrer des réservations pour un client<br>Enregistrer les ventes au comptoir  |
| Client         | Consulter les quantités disponibles par produit                                    |
### 4. Identifer les fonctionnalités attendues
Lister les fonctionnalités que l'on se propose d'implémenter.

**Exemple :**
#### Gestion des clients
- Ajouter un nouveau client
- Rechercher une fiche client
- Modifier la fiche d'un client existant
- Supprimer un client
#### Gestion de la liste des produits
- Ajouter un nouveau type de produit
- Rechercher un type de produit
- Supprimer un type de produit existant
#### Gestion du stock de produits
- Afficher les quantités disponibles par produit
- Modifier la quantité disponible par produit
#### Gestion des réservations
- Enregistrer une réservation d'un produit en une certaine quantié pour un client
- Rechercher une réservation sur base du nom d'un client
- Supprimer une réservation 
#### Gestion des commandes
- Enregistrer une commande au comptoir

### 5. Modélisation
[Modéliser](Modelisation/0-Modelisation.md) est fort utile pour communiquer avec le client et documenter un projet.
Le modèle utilisé dépendra du point de vue adopté (avec qui parle-t'on : informaticien, manager,...), et de l'objectif poursuivi.
Pour une communication avec un client autour des fonctionnalités du système et des acteurs en interaction avec celui-ci; on privilégiera plutôt un [diagramme de Use Case](Modelisation/1-Use%20Case.md).

### 6. Contraintes techniques
Dans un cahier des charges il est également d'usage d'identifier les technologies utilisées et d'en préciser les limites (mais également en expliquer les avantages) : langage, framework, base de donnée, OS supportés, licences requises,... 















