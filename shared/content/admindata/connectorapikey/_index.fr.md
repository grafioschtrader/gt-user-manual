---
title: "Clé API du connecteur"
date: 2022-02-28T01:54:47+01:00
draft: false
weight: 50
archetype: "default"
---
Certaines sources de données externes exigent une **clé API**, quelle que soit leur offre. Un utilisateur disposant des droits d’**administrateur** peut consulter et modifier ces **clés API**.

## Créer et modifier une clé API du connecteur
Une clé API et le type d’abonnement peuvent être définis pour chaque source de données prise en charge. Une clé API du connecteur se crée, se modifie et se supprime dans la zone principale, dans la vue Clé API du connecteur. Sous **Données administratives**, ouvrez **Réservé à l’administrateur** et sélectionnez l’onglet **Clé API du connecteur**.
- **Créer** une clé API du connecteur via le menu contextuel.
- **Modifier** une clé API du connecteur via le menu contextuel lorsqu’une clé est sélectionnée.
- **Supprimer** une clé API du connecteur via le menu contextuel lorsqu’une clé est sélectionnée.

## Propriétés et colonnes du tableau
La propriété **Source de données** est unique et indique si {{< app short >}} dispose d’un connecteur pour cette source de données.
- **Source de données** : nom de la source de données.
- **Clé API** : la clé API de la source de données.
- **Type d’abonnement** : la plupart des sources de données ont une offre échelonnée. {{< app short >}} peut utiliser l’offre de la source de données selon le type d’abonnement.

{{% callout note %}}
**La clé API est chiffrée dans la base de données**\
La **clé API** est enregistrée chiffrée dans la base de données. {{< app short >}} utilise comme mot de passe la variable d’environnement `JASYPT_ENCRYPTOR_PASSWORD`, qui est aussi utilisée par `application.properties`.
{{% /callout %}}
