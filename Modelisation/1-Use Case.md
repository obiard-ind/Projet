Les diagrammes de use case sont une des notations UML permettant de décrire un système.  
Ils font partie de la famille des diagrammes de comportement (behavior diagrams); lesquels s'attachent à décrire les interactions du système; la manière dont celui-ci fonctionne et réagit.

Les diagrammes de use case s'attachent à décrire les interactions du système **du point de vue de ses utilisateurs**.
## Utilité
Ils sont très utilisés dans la <u>phase d'analyse</u> d'un projet; afin d'identifier les **besoins fonctionnels** et les **acteurs** en interaction avec le système.

Ils sont aisés à comprendre; et constituent dès lors un outil simple pour <u>communiquer</u> avec le client autour des fonctionnalités du système.

Ils seront également intégrés à la <u>documentation</u> du produit qui sera remise avec les délivrables au client.
## Composants
Dans un diagramme de Use Case, on identifiera 3 composants :

![](attachments/UC-SystemeDeReservation%201.png)
#### Les acteurs :
Il s'agit d'entités (utilisateurs, mais aussi systèmes externes) qui interagissent avec le système; mais n'en font pas partie.  Ils sont représentés par un petit bonhomme identifié par son rôle (eg. 'acheteur', 'administrateur', 'vendeur', 'client',...)

Un acteur doit être vu comme un ensemble de rôles (eg. Vendeur, Administrateur,...) qui interagissent avec *Uses Case* proposés par le système.

C'est à partir d'eux que sont déclenchés les cas d'utilisation (use case) situés dans le système.
Il sont les utilisateurs des fonctionnalités principales du système.

![](attachments/acteurs.png)
#### Le système : 
Il peut être défini comme l'ensemble des fonctionnalités offertes par le système.

Il est représenté à l'aide d'un rectangle qui délimite la frontière entre l'extérieur du système (où se trouvent les acteurs) et l'intérieur de celui-ci (où se trouvent les 'use case').  Il est identifié par son nom.

![](attachments/UC-Systeme.png)
#### Les Use Case (UC) :
Un Use Case (cas d'utilisation, en français), décrit une interaction complète avec le système dans l'intention d'atteindre un but précis.

Celui-ci est décrit **du point de vue de l'acteur** qui l'utilise.

Celui-ci exprime un besoin, et apporte une **plus-value** à l'utilisateur (eg. 'se logger' ou 'sélectionner un produit' n'apportent rien du point de vue de l'utlisateur; il s'agit davantage de fonctionnalités qui viennent en support à la réalisation du Use Case)

**Exemples** : 'Enregistrer une commande', 'Imprimer une facture', 'Créer un utilisateur'.

Ils sont représentés sous forme d'ellipse contenant l'intention, le but à atteindre; et son reliés aux acteurs qui les utilisent.  
Le libellé que les décrit est généralement une phrase courte commençant par un verbe.

![](attachments/UC-UseCase.png)

# Etapes pour la modélisation
**Rem** : nous nous limiterons ici à décrire les acteurs et les UC principaux uniquement.
## 1. Identifier les acteurs principaux
Les acteurs principaux sont les acteurs évidents qui interagissent avec les UC.
Pour rappel : un acteur est conçu comme un ensemble de rôles (eg. Médecin, Voyageur, Administrateur, Client...)
## 2. Identifier les UC principaux
Ils permettent d'identifier les besoins, les intentions des utilisateurs du système.
C'est là que réside leur intérêt dans la communication avec le client.
# 3. Créer un scénario d'interaction
**Rem** : nous ne décrirons ici que les scénarii principaux de réussite (pas les scénarii alternatifs; notamment en cas d'échec)

<u>Pour chaque Use Case</u> identifié; on écrira un scénario d'interaction.
Celui-ci décrit des séquences d'interaction entre le système et l'utilisateur / acteur.

Il prendra la forme d'un document comportant les informations suivantes :
- Le nom de l'UC qu'il décrit
  Eg : Enregistrer une réservation
- Brève description de l'objectif poursuivi par cette UC (1 ligne)
  Eg : Le vendeur enregistre la réservation d'un client.
- Pré-condition : condition devant être vérifiées pour pouvoir réaliser cette UC
  Eg : Le vendeur est authentifié ET le client existe.
- Post-condition : condition vraie après que l'UC a été réalisée
  Eg : Une réservation a été enregistrée au nom d'un client.
- Le Scénario principal : 
	- il décrit la séquence d'interactions entre l'utilisateur et le système
	- les interactions sont numérotées.

| <u>Nom</u> : Enregistrer une réservation<br><u>Description</u> : Un vendeur enregistre une réservation pour un client<br><u>Précondition</u> :<br>    - Le vendeur est authentifié<br>	- Le client existe dans le système<br><u>Postcondition</u> :<br>    - La réservation a été enregistrée<br>	- Le système est disponible |                                                                               |
| :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| Scénario principal : réussite                                                                                                                                                                                                                                                                                                 |                                                                               |
| **Vendeur**                                                                                                                                                                                                                                                                                                                   | **Système**                                                                   |
| 1. Le vendeur demande la fiche du client                                                                                                                                                                                                                                                                                      |                                                                               |
|                                                                                                                                                                                                                                                                                                                               | 2. Le système affiche la fiche du client                                      |
| 3. Le vendeur demande à ajouter une réservation pour ce client                                                                                                                                                                                                                                                                |                                                                               |
|                                                                                                                                                                                                                                                                                                                               | 4. Le système renvoie la liste des produits disponibles et en quelle quantité |
| 5. Le vendeur sélectionne un produit et indique une quantité à réserver                                                                                                                                                                                                                                                       |                                                                               |
|                                                                                                                                                                                                                                                                                                                               | 6. Le système vérifie que le produit est disponible dans la quantité demandée |
|                                                                                                                                                                                                                                                                                                                               | 7. Le système enregistre la réservation                                       |
|                                                                                                                                                                                                                                                                                                                               | 8. Le système met à jour le stock disponible                                  |
|                                                                                                                                                                                                                                                                                                                               | 9. Le système informe le vendeur que la réservation a été enregistrée         |
| 10. Le vendeur valide la confirmation                                                                                                                                                                                                                                                                                         |                                                                               |
|                                                                                                                                                                                                                                                                                                                               | 11. Le système revient à la page principale                                   |










