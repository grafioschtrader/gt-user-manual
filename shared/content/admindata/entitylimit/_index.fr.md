---
title: "Limite par classe d’information"
date: 2026-11-16T12:00:00+01:00
draft: false
weight: 70
archetype: "default"
---
{{< app short >}} limite à de nombreux endroits la quantité de données qui peuvent être créées. Ces restrictions s’appellent des **limites**. Une limite se rapporte toujours à une [classe d’information]({{% relref "/glossar" %}}), d’où le nom de la vue qui les gère : **Limite par classe d’information**. Sous **Données administratives**, ouvrez **Réservé à l’administrateur** et sélectionnez l’onglet **Limite par classe d’information**.

Une limite répond à l’une de deux questions : combien d’entrées d’une classe d’information peuvent exister au total, ou combien d’opérations un utilisateur peut effectuer sur elle en une journée. Ces restrictions protègent contre une inondation de données, en particulier par un accès qui contourne l’interface utilisateur et s’adresse directement à l’interface de programmation.

## Les trois types de limite
Chaque limite appartient à exactement un **type de limite**, qui détermine ce qui est compté.

| Type de limite | Signification |
|---|---|
| **Nombre total** | Le nombre maximal d’entrées pouvant exister durablement. C’est toujours l’effectif actuel qui est compté ; supprimer des entrées libère donc de la place. |
| **Modifications par jour** | Le nombre maximal d’opérations de création, de modification et de suppression qu’un utilisateur peut effectuer en un jour calendaire sur cette classe d’information. |
| **Consultations par jour** | Le nombre maximal de consultations par jour calendaire. |

Pour une limite du type **Nombre total**, il faut en outre indiquer selon quel point de vue le comptage s’effectue. La colonne **Compté par** offre trois possibilités : **Client** compte uniquement les entrées du client concerné, **Créateur** compte les entrées qu’un utilisateur déterminé a créées, et **À l’échelle du système** compte toutes les entrées, quelle que soit leur origine. S’il s’agit d’une limite portant sur les composants d’une entrée de niveau supérieur, la colonne **Élément** nomme ce composant, et la colonne **Portée du comptage** détermine si le comptage se fait **Par élément** ou **Sur l’ensemble**. Les deux types de limite journaliers n’ont ni portée du comptage ni indication de comptage et laissent ces colonnes vides.

## Champ d’application d’une limite
Plusieurs lignes peuvent exister pour la même limite, différant par leur champ d’application. Une ligne sans **Rôle** ni **Utilisateur** est la **valeur par défaut** et s’applique à tous. Une ligne avec un rôle s’applique à tous les utilisateurs de ce rôle, une ligne avec un utilisateur seulement à cet utilisateur.

{{< app short >}} détermine dans un ordre fixe la valeur effectivement applicable à un utilisateur :

```mermaid
graph TD
    A[Limite recherchée pour un utilisateur] --> B{Ligne pour cet utilisateur ?}
    B -- oui --> B1[Cette valeur s’applique]
    B -- non --> C{Ligne pour le rôle le plus privilégié de l’utilisateur ?}
    C -- oui --> C1[Cette valeur s’applique]
    C -- non --> D{Ligne avec la valeur par défaut ?}
    D -- oui --> D1[Cette valeur s’applique]
    D -- non --> E[Aucune restriction]
```

Deux particularités de cet ordre sont importantes. Premièrement, pour les rôles, seul le **rôle le plus privilégié** de l’utilisateur est pris en compte ; l’ordre est Administrateur, Utilisateur privilégié, Utilisateur sans limites, Utilisateur avec limites. Une ligne pour un rôle inférieur que le même utilisateur possède aussi n’est pas utilisée. Deuxièmement, une ligne absente ne signifie pas un blocage, mais **aucune restriction** : une classe d’information pour laquelle aucune ligne n’existe est illimitée.

Si la colonne **Valable jusqu’au** est renseignée et que cette date est passée, la ligne est ignorée et la recherche se poursuit à l’étape suivante. Les lignes expirées ne sont pas supprimées automatiquement ; elles restent visibles dans le tableau et peuvent être supprimées par l’administrateur.

## Propriétés et colonnes du tableau
- **Entité** : la classe d’information à laquelle la limite s’applique.
- **Données** : un symbole indiquant si la classe d’information contient des **données privées** d’un client individuel ou des **données partagées** disponibles pour tous les clients. Le texte correspondant apparaît comme info-bulle lorsque vous survolez le symbole.
- **Type de limite** : Nombre total, Modifications par jour ou Consultations par jour.
- **Élément** : le composant compté pour une limite portant sur une entrée de niveau supérieur. Reste vide sinon.
- **Portée du comptage** : Sur l’ensemble ou Par élément. Renseignée uniquement pour une limite avec élément.
- **Compté par** : Client, Créateur ou À l’échelle du système. Renseigné uniquement pour le type Nombre total.
- **Rôle** : le rôle d’utilisateur auquel cette ligne s’applique. Vide pour la valeur par défaut et pour une ligne propre à un utilisateur.
- **Utilisateur** : l’identifiant de l’utilisateur auquel cette ligne s’applique. Vide pour la valeur par défaut et pour une ligne propre à un rôle.
- **Limite** : la valeur à ne pas dépasser.
- **Valable jusqu’au** : la date jusqu’à laquelle cette ligne est appliquée. Si le champ est vide, la ligne est illimitée dans le temps.

Le tableau réunit tous les types de limite et devient donc long. C’est pourquoi la **ligne de filtre** est affichée d’emblée et permet de restreindre le tableau par entité, type de limite, portée du comptage, compté par ou rôle. Le menu contextuel permet de la masquer avec **Afficher/masquer la ligne de filtre** ; les filtres saisis sont alors réinitialisés.

## Créer, modifier et supprimer une limite
- **Créer** une limite via le menu contextuel.
- **Modifier** une limite via le menu contextuel lorsqu’une ligne est sélectionnée.
- **Supprimer** une limite via le menu contextuel lorsqu’une ligne est sélectionnée.

Dans la boîte de dialogue, la limite est déterminée par un seul champ de sélection. Les entrées proposées nomment la classe d’information et, le cas échéant, l’élément, suivis du type de limite, de la portée du comptage et de l’indication de comptage entre parenthèses. Ce choix est nécessaire parce que certaines classes d’information portent plusieurs limites.

Les champs **Type de limite** et **Portée** découlent du choix effectué ; ils sont seulement affichés. Lors de la création d’une limite, la valeur par défaut prévue est reprise comme proposition dans le champ **Limite**. Sont modifiables :

- **Rôle** : le rôle d’utilisateur auquel la limite doit s’appliquer. Si le champ reste vide et que la boîte de dialogue n’a pas été ouverte depuis l’administration des utilisateurs, la valeur par défaut pour tous est créée. Une limite s’applique soit à un rôle, soit à un utilisateur individuel, jamais aux deux.
- **Limite** : la valeur maximale. Les valeurs admises vont de 1 à 1'000'000 ; certaines limites ont en plus une restriction plus étroite. Ces règles suivent la même syntaxe que les [règles de saisie des paramètres globaux]({{% relref "/admindata/globalsettings" %}}).
- **Valable jusqu’au** : la date jusqu’à laquelle la limite est appliquée. Si le champ est vide, la limite est illimitée dans le temps.

La limite choisie ne peut plus être modifiée par la suite, car elle identifie la ligne ; le champ de sélection est donc verrouillé lors de la modification. De même, une seule ligne existe par limite et par champ d’application ; le choix ne propose donc plus les entrées déjà attribuées.

{{% callout warning %}}
La **valeur par défaut** d’une limite prévue du type Nombre total ne peut pas être supprimée, seulement modifiée. Sans elle, la limite serait illimitée, ce qui ne doit pas arriver par inadvertance. Pour ces lignes, la suppression n’est pas proposée dans le menu contextuel. Les lignes pour un rôle ou un utilisateur ainsi que toutes les lignes des deux types journaliers peuvent être supprimées sans restriction.
{{% /callout %}}

## Que se passe-t-il en cas de dépassement
Si une limite du type **Nombre total** est atteinte, aucune nouvelle entrée ne peut être créée tant que des entrées existantes n’ont pas été supprimées ou que l’administrateur n’a pas relevé la valeur.

Si une limite du type **Modifications par jour** est atteinte, l’utilisateur reçoit un avertissement et peut demander une augmentation. Le déroulement de cette demande est décrit sous [Paramètres des utilisateurs]({{% relref "/admindata/user" %}}). Atteindre cette limite relève de l’usage normal et n’est pas compté comme une infraction.

Il en va autrement de la limite **Consultations par jour** : le compteur **Dépassement de la limite de requêtes** de l’utilisateur est en plus augmenté. Si ce compteur dépasse le seuil défini dans les paramètres globaux, l’utilisateur est bloqué et doit être débloqué par l’administrateur.

{{% callout note %}}
La vérification d’une limite et l’écriture de la nouvelle entrée ne se font pas d’un seul tenant. Si plusieurs requêtes du même utilisateur arrivent simultanément, une limite peut donc être dépassée du nombre de requêtes simultanées ; la requête suivante est alors refusée. Les limites sont conçues comme une protection contre l’inondation et non comme une comptabilité exacte.
{{% /callout %}}
