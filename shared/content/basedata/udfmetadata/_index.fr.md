---
title: "Champs supplémentaires"
date: 2026-11-12T12:00:00+01:00
draft: false
weight: 50
archetype: "default"
---
{{< app short >}} prédéfinit les **propriétés** des **classes d’information**. Il serait parfois pratique que l’utilisateur puisse définir ses propres propriétés pour une classe d’information. C’est pourquoi l’utilisateur peut créer des **propriétés personnalisées** pour certaines classes d’information.

Cette fonction se compose donc de **deux parties** : une partie dans laquelle les propriétés des **champs supplémentaires sont définies**, et une autre dans laquelle ces **champs supplémentaires sont remplis**. Le remplissage se fait lors de la modification de la classe d’information.

## Créer et modifier
Certaines fonctions peuvent toujours être exécutées, d’autres dépendent de la définition sélectionnée dans le tableau.

### Fonctions de la vue
Un **champ supplémentaire** se crée, se modifie et se supprime dans la **zone principale**, dans la vue **Champs supplémentaires**. Vous atteignez cette **vue** dans la **zone de navigation** sur l’élément statique « Champs supplémentaires ». Elle comporte deux onglets. L’onglet **Mes champs supplémentaires** contient le tableau **Définition générale du champ supplémentaire**. Il montre vos propres champs supplémentaires, les champs supplémentaires pour tous les utilisateurs et ceux que vous avez adoptés d’autres utilisateurs. L’onglet **Champs supplémentaires partagés** montre les champs supplémentaires d’autres utilisateurs que vous pouvez adopter, voir [Partager et adopter des champs supplémentaires](#partager-adopter).
+ **Créer** une définition de champ supplémentaire via le **menu contextuel**.
+ **Modifier** un **champ supplémentaire** via le **menu contextuel** lorsqu’une définition est **sélectionnée**.
+ **Supprimer** une définition de champ supplémentaire via le **menu contextuel** lorsqu’une définition est **sélectionnée**.

### Fonctions des champs supplémentaires généraux
Les **champs supplémentaires généraux** ne vous intéressent peut-être pas. Vous pouvez donc les désactiver ; ils ne sont alors plus affichés dans les **classes d’information** concernées. L’activation ou la désactivation se fait via le **menu contextuel** de la ligne sélectionnée d’une **définition de champ supplémentaire général**.

## Propriétés et colonnes du tableau
La définition d’un champ supplémentaire exige quelques indications. Des types de données préservent la structure des données ; ils servent à vérifier la plausibilité des saisies lors du remplissage ultérieur. Le tri, le filtrage et d’éventuels calculs futurs ne fonctionnent correctement que si le type de données est indiqué.
- **Objet d’information** : la classe d’information à laquelle le champ supplémentaire est ajouté.
- **Ordre dans l’interface** : les champs de saisie sont classés selon ce numéro croissant.
- **Nom de la propriété** : le texte qui apparaît dans l’en-tête de colonne du tableau ou à gauche ou au-dessus du champ de saisie ou d’affichage.
- **Texte d’aide** : le nombre de caractères du nom de la propriété est limité ; une description plus détaillée peut donc être indiquée. Elle est affichée comme info-bulle dans l’en-tête de colonne, au champ de saisie ou à côté du nom de propriété d’un champ d’affichage.
- **Type de données** : seules certaines combinaisons de **type de données** et de longueur de champ sont possibles. Certains types de données ne demandent pas de longueur de saisie :
  - **Date** : propriété de date sans heure.
  - **Date et heure** : propriété de date avec heure.
  - **Oui/Non** : une case à cocher représente une propriété oui/non.
  - **URL de site web** : un lien vers une page web. La longueur maximale d’une URL est de 256 caractères.
  - **Longueur de saisie ou limite** : les types de données suivants exigent une longueur de saisie ou une limite.
    - **Numérique** : indiquez la **longueur totale du nombre décimal** et le **nombre de décimales**, séparés par une virgule. Le séparateur n’est pas compté dans la longueur totale. Exemple : la plage de « 5,4 » va de -9.9999 à 9.9999, « . » étant ici le séparateur.
    - **Nombre entier** : indiquez les valeurs entières **minimale** et **maximale**, séparées par une virgule. La plage peut inclure des nombres négatifs. Exemple : « -10,99 » couvre la plage de -10 à 99.
    - **Chaîne de caractères** : indiquez, séparées par une virgule, la longueur **minimale** et **maximale** de la chaîne. La longueur maximale ne doit pas dépasser 2048 caractères.
- **Partage** : avec **Non partagé**, le champ supplémentaire reste privé. Avec **Lecture seule** ou **Lecture et écriture**, d’autres utilisateurs peuvent adopter le champ supplémentaire, voir [Partager et adopter des champs supplémentaires](#partager-adopter).
- **Propriétaire** : cette colonne indique l’ID d’utilisateur du propriétaire. Si l’administrateur le permet avec le paramètre global **g.user.nickname.visible**, son pseudonyme apparaît en plus. Pour un champ supplémentaire pour tous les utilisateurs et pour un champ sans propriétaire, la colonne reste vide.
- **Abonnés** : pour vos propres champs supplémentaires, cette colonne indique combien d’autres utilisateurs ont adopté le champ.

## Partager et adopter des champs supplémentaires {#partager-adopter}
Certains champs supplémentaires demandent beaucoup d’efforts d’entretien. Afin que chaque utilisateur n’ait pas à saisir à nouveau la même information, le **propriétaire** peut partager un champ supplémentaire avec les autres utilisateurs de la même instance {{< app short >}}. Un autre utilisateur **adopte** le champ dans ses propres champs supplémentaires et voit désormais les mêmes valeurs. Un champ supplémentaire partagé a **un seul jeu de valeurs** pour tous les participants : une valeur n’est enregistrée qu’une fois par champ et par entité, il n’y a pas de valeurs propres à chaque utilisateur. Les champs supplémentaires pour tous les utilisateurs ne peuvent être ni partagés ni adoptés.

{{% callout style="warning" title="Visibilité" %}}
La définition d’un champ supplémentaire partagé, c’est-à-dire le nom, le texte d’aide et le type de données, est visible pour tous les utilisateurs de l’instance dans l’onglet **Champs supplémentaires partagés**. Chaque utilisateur qui adopte le champ voit toutes ses valeurs pour les entités auxquelles il a accès. Ne partagez donc que des champs dont vous souhaitez partager le contenu.
{{% /callout %}}

### Définir le partage
Vous choisissez le **Partage** dans la boîte de dialogue de modification de votre champ supplémentaire.
| Partage | Signification |
|---|---|
| **Non partagé** | Le champ supplémentaire et ses valeurs n’appartiennent qu’à vous. C’est la valeur par défaut. |
| **Lecture seule** | D’autres utilisateurs peuvent adopter le champ supplémentaire et voir ses valeurs. Vous seul pouvez modifier les valeurs. |
| **Lecture et écriture** | D’autres utilisateurs peuvent adopter le champ supplémentaire et aussi définir, modifier et vider ses valeurs. |

Si vous partagez un champ supplémentaire existant, vos valeurs actuelles deviennent le jeu de valeurs commun. Vous pouvez passer à tout moment de **Lecture seule** à **Lecture et écriture** et inversement. **Non partagé** ne peut en revanche être choisi que tant qu’aucun autre utilisateur n’a adopté le champ ; sinon, ce choix manque dans la boîte de dialogue. Si vous retirez le partage, les valeurs communes redeviennent vos valeurs privées.

### Adopter un champ supplémentaire
L’onglet **Champs supplémentaires partagés** liste les champs supplémentaires partagés des autres utilisateurs que vous n’avez pas encore adoptés, avec le nom, le texte d’aide, le type de données, le partage et le propriétaire. Dans le **menu contextuel**, choisissez **Adopter le champ supplémentaire**. La boîte de dialogue affiche les indications du champ ; vous déterminez uniquement votre propre **Ordre dans l’interface** parmi les numéros encore libres chez vous. Après l’enregistrement, le champ disparaît de cet onglet et apparaît dans l’onglet **Mes champs supplémentaires** ainsi que partout où vous remplissez et consultez des champs supplémentaires. Si vous utilisez déjà un champ supplémentaire du même nom, l’élément de menu est désactivé. Le nombre de champs supplémentaires que vous pouvez adopter est fixé par l’administrateur sous [Limite]({{% relref "/admindata/entitylimit" %}}) avec le **Nombre maximal de champs supplémentaires adoptés**, 50 par défaut.

Dans l’onglet **Mes champs supplémentaires**, vous ne modifiez, pour un champ adopté, que votre propre ordre via **Modifier**. Avec **Cesser d’utiliser le champ**, vous retirez le champ de vos champs supplémentaires ; les valeurs restent disponibles pour les autres participants. Le tableau suivant montre qui peut faire quoi.
| Action | Propriétaire | Utilisateur avec « Lecture seule » | Utilisateur avec « Lecture et écriture » | Utilisateur, champ sans propriétaire |
|---|:-:|:-:|:-:|:-:|
| Modifier la définition et le partage | ✓ | – | – | – |
| Modifier son propre ordre dans l’interface | ✓ | ✓ | ✓ | ✓ |
| Voir les valeurs | ✓ | ✓ | ✓ | ✓ |
| Définir, modifier ou vider une valeur | ✓ | – | ✓ | – |
| Supprimer le champ supplémentaire | ✓ | – | – | – |
| Cesser d’utiliser le champ | – | ✓ | ✓ | ✓ |
| Devenir propriétaire | – | – | – | ✓ |

### Supprimer et devenir propriétaire
Le propriétaire peut supprimer son champ supplémentaire à tout moment. Si d’autres utilisateurs ont adopté le champ, la demande de confirmation indique leur nombre. Le champ reste alors disponible pour ces utilisateurs avec toutes ses valeurs, mais n’a plus de **propriétaire** : personne ne peut modifier la définition ou les valeurs, rien ne remplit le champ automatiquement et il n’est plus proposé dans l’onglet **Champs supplémentaires partagés**. Vous reconnaissez un tel champ à la colonne **Propriétaire** vide. Il en va de même lorsque le propriétaire supprime son compte d’utilisateur. Les utilisateurs ne reçoivent pas de notification.

Chaque utilisateur d’un champ supplémentaire sans propriétaire peut choisir **Devenir propriétaire** dans le **menu contextuel**. Il obtient ainsi le contrôle complet du champ, qui compte désormais parmi ses propres champs supplémentaires ; le partage et les autres utilisateurs sont conservés. Si plusieurs utilisateurs veulent devenir propriétaires, le premier l’emporte. Lorsque le dernier utilisateur cesse d’utiliser un champ sans propriétaire, celui-ci est définitivement supprimé avec ses valeurs.
```mermaid
stateDiagram-v2
    state "Privé" as P
    state "Partagé" as F
    state "Sans propriétaire" as O
    [*] --> P: Créer
    P --> F: Choisir Lecture seule ou Lecture et écriture
    F --> P: Choisir Non partagé, seulement sans utilisateurs
    F --> O: Le propriétaire supprime, le champ a des utilisateurs
    O --> F: Un utilisateur devient propriétaire
    P --> [*]: Supprimer
    F --> [*]: Supprimer, le champ n’a pas d’utilisateurs
    O --> [*]: Le dernier utilisateur cesse de l’utiliser
```
Lors de l’exportation de vos données personnelles, un champ supplémentaire adopté apparaît avec ses valeurs comme s’il vous appartenait.
