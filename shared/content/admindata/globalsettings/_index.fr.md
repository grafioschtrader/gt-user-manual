---
title: "Paramètres globaux"
date: 2026-11-28T12:00:00+01:00
draft: false
weight: 30
archetype: "default"
---
Ce tableau contient les **paramètres globaux** de {{< app short >}}. La modification des propriétés est réservée à l’administrateur.

{{% callout note %}}
Les **limites** ne font pas partie de ce tableau. Elles sont gérées dans la vue [Limite par classe d’information]({{% relref "/admindata/entitylimit" %}}). Les paramètres globaux contiennent les seuils de blocage d’un utilisateur, `g.max.security.breach.count` et `g.max.limit.request.exceeded.count` ; ce ne sont pas des limites de données, voir [Droits des utilisateurs]({{% relref "/intro/userrights" %}}).
{{% /callout %}}

## Modifier les paramètres globaux
Seul l’administrateur peut les modifier, et seule la **valeur de la propriété** des paramètres existants peut être changée.

## Propriétés et colonnes du tableau
Les propriétés sont explicites et ne sont pas détaillées davantage.

## Paramètres particuliers
La signification de certains paramètres est décrite ailleurs dans ce document. Seuls sont mentionnés ici les paramètres plus complexes ou qui ne sont pas expliqués ailleurs.

### Paramètre de mot de passe (g.password.regex.properties)
Cette propriété permet de fixer une force minimale du mot de passe. Dans la vue, ce paramètre a une ligne de tableau dépliable qui montre le réglage actuel. Une expression régulière définit l’exigence minimale d’un mot de passe valable. Quelques exemples :

- "^(?=.*[A-Za-z])(?=.*\d)[A-Za-z\d]{8,}$" : au moins huit caractères, au moins une lettre et un chiffre.
- "^(?=.*[A-Za-z])(?=.*\d)(?=.*[@$!%*#?&])[A-Za-z\d@$!%*#?&]{8,}$" : au moins huit caractères, au moins une lettre, un chiffre et un caractère spécial.
- "^(?=.*[a-z])(?=.*[A-Z])(?=.*\d)(?=.*[@$!%*?&])[A-Za-z\d@$!%*?&]{8,}$" : au moins huit caractères, au moins une majuscule, une minuscule, un chiffre et un caractère spécial.
- "^(?=.*[a-z])(?=.*[A-Z])(?=.*\d)(?=.*[@$!%*?&])[A-Za-z\d@$!%*?&]{8,10}$" : au moins huit et au plus dix caractères, au moins une majuscule, une minuscule, un chiffre et un caractère spécial.

Par défaut, le premier exemple est configuré. Les utilisateurs ne sont pas invités à saisir un nouveau mot de passe.

#### Paramètres du réglage de mot de passe
Les paramètres suivants doivent être présents :
- **regex** : l’expression régulière.
- **forceRegex** : si un mot de passe ne satisfait plus aux exigences de l’**expression régulière**, l’utilisateur peut être contraint d’en saisir un nouveau. Si « **forceRegex** » vaut « **true** », la boîte de dialogue de modification du mot de passe s’ouvre après la connexion lorsque la **force du mot de passe** n’est pas respectée. Si « **forceRegex** » vaut « **false** », les mots de passe existants restent acceptés et l’expression régulière ne s’applique qu’à la prochaine modification du mot de passe.
- **de**, **en**, **fr** : un texte d’aide ou d’erreur doit exister pour chaque langue de l’interface utilisateur. L’utilisateur doit pouvoir en déduire les exigences de l’expression régulière. Une règle enregistrée avant l’ajout d’une langue n’a pas encore de texte pour celle-ci ; l’interface affiche alors le texte anglais jusqu’au prochain enregistrement de la règle avec le texte manquant.

## Validation des règles de saisie des paramètres globaux
Afin que n’importe quelle valeur ne puisse pas être saisie, certaines valeurs de propriétés sont validées. La règle indique en même temps quelles valeurs sont acceptées. La même syntaxe est utilisée pour les valeurs de la [Limite par classe d’information]({{% relref "/admindata/entitylimit" %}}), où la règle appartient toutefois à la limite elle-même et non à la ligne individuelle.

Règles prises en charge

| Règle   | Syntaxe           | Description                                        | S’applique à   |
|---------|-------------------|----------------------------------------------------|----------------|
| min     | min:N             | Valeur minimale admise                             | propertyInt    |
| max     | max:N             | Valeur maximale admise                             | propertyInt    |
| enum    | enum:N1,N2,N3,... | La valeur doit être l’une des valeurs indiquées    | propertyInt    |
| pattern | pattern:REGEX     | La valeur doit correspondre au modèle regex        | propertyString |

Syntaxe

Les règles sont séparées par des virgules : regle1:valeur1,regle2:valeur2

Remarque : pour enum, les valeurs sont aussi séparées par des virgules, mais l’analyseur le gère correctement en ne coupant à `,` que lorsqu’un nom de règle suivi de `:` suit.

Exemples

| inputRule            | Description                          | Valeurs valables | Valeurs invalides |
|----------------------|--------------------------------------|------------------|-------------------|
| min:1,max:99         | Valeur entre 1 et 99                 | 1, 50, 99        | 0, 100, -5        |
| min:0,max:100        | Pourcentage                          | 0, 50, 100       | -1, 101           |
| enum:1,7,30,365      | Intervalles de jours déterminés      | 1, 7, 30, 365    | 2, 14, 60         |
| enum:0,1             | Entier de type booléen               | 0, 1             | 2, -1             |
| min:1                | Au moins 1 (sans limite supérieure)  | 1, 100, 9999     | 0, -1             |
| max:10               | Au plus 10 (sans limite inférieure)  | -5, 0, 10        | 11, 100           |
| pattern:^[A-Z]{2,3}$ | 2 à 3 majuscules                     | "CH", "USD"      | "ch", "EURO"      |
| pattern:^[a-z0-9.]+$ | Minuscules, chiffres et points       | "g.test"         | "G.Test"          |

Règles combinées

Plusieurs règles peuvent être combinées :

| inputRule                         | Description                                                        |
|-----------------------------------|--------------------------------------------------------------------|
| min:1,max:99                      | Validation de plage                                                |
| min:0,max:100,enum:0,25,50,75,100 | Plage + valeurs autorisées déterminées (enum est prioritaire)      |

## Adresse publique de l’instance
**g.public.base.url** contient l’adresse HTTPS publique de l’instance, par exemple `https://gl.example.org`, sans barre oblique finale. Elle fournit le lien de l’e-mail de [réinitialisation du mot de passe]({{% relref "/intro/register#mot-de-passe-oublie" %}}) et est une condition des [passkeys]({{% relref "/intro/settings#passkeys" %}}). Les passkeys exigent un nom d’hôte ; avec une adresse IP, {{< app short >}} ne les propose pas. Une passkey est liée à ce nom d’hôte : si vous le changez, toutes les passkeys enregistrées des utilisateurs deviennent inutilisables, tandis que les mots de passe et les applications d’authentification continuent de fonctionner. Avec `none`, aucun lien n’est envoyé par e-mail et aucune passkey n’est proposée. Le paramètre s’applique sans redémarrage.

## Visibilité du pseudonyme
Avec **g.user.nickname.visible**, vous déterminez si les utilisateurs de votre instance voient le **pseudonyme** des autres utilisateurs. Avec `0`, seul l’ID de l’utilisateur apparaît ; seul l’administrateur voit le pseudonyme. Avec `1`, tous les utilisateurs le voient. Après l’installation, `0` est configuré. Seules ces deux valeurs sont admises.
Le pseudonyme apparaît là où un utilisateur ne verrait sinon qu’un ID, actuellement dans la colonne **De** du tableau **Demande de modification de données pour l’utilisateur**. Si aucun pseudonyme n’est connu pour un utilisateur, l’ID reste affiché. Notez que le pseudonyme est alors visible pour tous les utilisateurs de l’instance. Le paramètre atteint un utilisateur lors de la connexion ; un utilisateur déjà connecté voit la modification après sa prochaine connexion. Pour en savoir plus sur l’ID de l’utilisateur, voir [Données et droits des utilisateurs]({{% relref "/intro/userrights" %}}).
