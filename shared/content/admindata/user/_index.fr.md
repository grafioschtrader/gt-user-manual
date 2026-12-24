---
title: "Paramètres des utilisateurs"
date: 2026-11-16T12:00:00+01:00
draft: false
weight: 60
archetype: "default"
---
Sous **Données administratives**, ouvrez **Réservé à l’administrateur** et sélectionnez l’onglet **Paramètres des utilisateurs**. L’administration des utilisateurs donne aux administrateurs le contrôle complet de tous les comptes d’utilisateur. Outre l’attribution du rôle, elle permet de définir des exceptions aux limites d’un utilisateur individuel sur une classe d’information déterminée ; les limites de l’installation dans son ensemble sont en revanche gérées dans la vue [Limite par classe d’information]({{% relref "/admindata/entitylimit" %}}). Voir aussi « [Utilisateur avec limites]({{% relref "/intro/userrights#utilisateur-avec-limites" %}}) ». En outre, le problème « [Protection des données de tiers et limite de requêtes]({{% relref "/intro/userrights#protection-donnees" %}}) » ne peut être résolu que par les fonctions proposées ici.

{{% callout note %}}
Les utilisateurs ordinaires peuvent modifier leurs propres paramètres, comme le pseudonyme, la langue et le mot de passe, via le menu principal. Ces fonctions ne nécessitent pas de droits d’administrateur. Les fonctions décrites ici sont réservées aux administrateurs.
{{% /callout %}}

## Tableau des utilisateurs
Le tableau des utilisateurs affiche tous les utilisateurs inscrits avec leurs principales propriétés. Il peut être trié selon toutes les colonnes.

### Propriétés et colonnes du tableau
- **ID** : l’ID interne unique de l’utilisateur.
- **Pseudonyme** : le pseudonyme choisi par l’utilisateur, éventuellement utilisé à la place de l’ID interne vis-à-vis des autres utilisateurs.
- **E-mail** : l’adresse e-mail de l’utilisateur, qui sert aussi d’identifiant de connexion. Elle ne peut plus être modifiée après l’inscription.
- **U** : un symbole indiquant qu’une proposition de modification existe pour cet utilisateur. Voir la section [Propositions de modification](#propositions-modification).
- **L** : un symbole indiquant que des propositions de modification de limite existent pour cet utilisateur.
- **Rôle le plus privilégié** : le rôle le plus élevé attribué à l’utilisateur.
- **Actif** : indique si l’utilisateur peut se connecter. Les utilisateurs désactivés ne peuvent plus se connecter.
- **Langue et pays** : le réglage linguistique de l’utilisateur, qui détermine la langue de l’application et la présentation des dates et des nombres.
- **Heure locale +/- égale UTC** : l’écart par rapport à l’heure UTC en minutes, utilisé pour afficher correctement les heures pour l’utilisateur.
- **Infraction données tierces/limite de données** : compteur des infractions à la protection des données de tiers. Lorsqu’il dépasse un seuil configuré, l’utilisateur est automatiquement bloqué.
- **Dépassement de la limite de requêtes** : compteur des dépassements de la limite de requêtes. Le dépassement d’un seuil entraîne lui aussi le blocage automatique de l’utilisateur.

### Ligne dépliable
Les limites définies spécialement pour un utilisateur peuvent être consultées en dépliant sa ligne. Il s’agit en règle générale d’exceptions pour des utilisateurs du rôle « Utilisateur avec limites », qui limitent le nombre d’opérations de création, de modification et de suppression par jour sur une classe d’information déterminée.

La vue détaillée affiche un tableau avec les colonnes suivantes :
- **Entité** : la classe d’information à laquelle la limite s’applique.
- **Type de limite** : ce qui est limité, en règle générale « Modifications par jour ». Voir [Limite par classe d’information]({{% relref "/admindata/entitylimit" %}}).
- **L** : un symbole indiquant qu’une proposition de modification existe pour cette limite.
- **Limite** : la valeur à ne pas dépasser.
- **Valable jusqu’au** : la date d’expiration de la limite. Après cette date, la limite n’est plus appliquée. Si le champ est vide, la limite est illimitée dans le temps.

{{% callout note %}}
Cette vue n’affiche que les limites de l’utilisateur sélectionné. La valeur par défaut d’une limite et les limites valables pour tout un rôle sont gérées dans la vue [Limite par classe d’information]({{% relref "/admindata/entitylimit" %}}), qui montre aussi toutes les limites de l’installation d’un coup d’œil.
{{% /callout %}}

## Modifier un utilisateur
Un utilisateur se modifie via le menu contextuel. Les propriétés suivantes peuvent être changées :

- **Pseudonyme** : il comporte entre 2 et 30 caractères et doit être unique dans {{< app >}}.
- **Rôle le plus privilégié** : le rôle le plus élevé de l’utilisateur (Utilisateur avec limites, Utilisateur sans limites, Utilisateur privilégié, Administrateur).
- **Actif** : cette case permet d’activer ou de désactiver un utilisateur.
- **Heure locale +/- égale UTC** : le fuseau horaire en minutes par rapport à l’heure UTC peut être corrigé manuellement si la détection automatique ne fonctionne pas correctement. Les valeurs admises vont de -720 à +720 minutes.
- **Infraction données tierces/limite de données** : ce compteur peut être remis à zéro pour débloquer un utilisateur. La valeur peut aller de 0 à 99.
- **Dépassement de la limite de requêtes** : ce compteur peut lui aussi être remis à zéro pour lever le blocage. La valeur peut aller de 0 à 99.

{{% callout info %}}
L’adresse e-mail ne peut plus être modifiée après l’inscription, car elle sert d’identifiant de connexion et d’identification de l’utilisateur.
{{% /callout %}}

## Gérer les limites propres à un utilisateur
Pour un utilisateur individuel, des limites peuvent être définies qui remplacent la valeur applicable à son rôle. Elles limitent le plus souvent le nombre quotidien d’opérations de création, de modification et de suppression sur une classe d’information déterminée. Cela permet un contrôle fin, particulièrement utile pour les nouveaux utilisateurs.

### Créer ou modifier une limite
Une limite se crée ou se modifie via le menu contextuel. La même boîte de dialogue que dans la vue [Limite par classe d’information]({{% relref "/admindata/entitylimit" %}}) est utilisée, mais sans choix de rôle : la limite s’applique ici toujours à l’utilisateur sélectionné. Les propriétés suivantes sont définies :

- **Entité** : choix de la classe d’information et du type de limite. Le choix est chargé depuis le système et comprend pratiquement toutes les classes d’information. Après la création, il ne peut plus être modifié, car il identifie la limite.
- **Type de limite** et **Portée** : découlent du choix effectué ; ils sont seulement affichés et ne peuvent pas être modifiés.
- **Limite** : la valeur maximale, en règle générale le nombre d’opérations de création, de modification et de suppression que l’utilisateur peut effectuer par jour sur cette classe d’information. Les valeurs admises vont de 1 à 1'000'000 ; certaines limites ont une restriction plus étroite.
- **Valable jusqu’au** : la date jusqu’à laquelle la limite est valable. Elle permet des exceptions limitées dans le temps, par exemple pendant une phase d’essai. Si le champ est vide, la limite est illimitée dans le temps.

Les limites saisies sont affichées dans la ligne dépliable sous l’utilisateur concerné. Le menu contextuel du tableau des limites permet de les modifier ou de les supprimer.

{{% callout tip %}}
Les limites sont particulièrement utiles pour accorder d’abord un accès restreint aux nouveaux utilisateurs. Après une période probatoire, elles peuvent être relevées ou supprimées en changeant le rôle de l’utilisateur en « Utilisateur sans limites » ou supérieur.
{{% /callout %}}

## Changer le propriétaire des entités
Il peut être nécessaire de transférer le propriétaire d’entités à un autre utilisateur, par exemple lorsqu’un utilisateur quitte le système ou que des données doivent être consolidées.

Le menu contextuel propose la fonction **Changer le propriétaire des entités**. L’utilisateur sélectionné dans le tableau est l’utilisateur source, et un utilisateur cible doit être choisi dans une liste. Toutes les entités créées par l’utilisateur source sont alors attribuées à l’utilisateur cible.

{{% callout warning %}}
Cette opération est irréversible. Le nombre d’entités transférées est affiché à la fin de l’opération.
{{% /callout %}}

## Supprimer le second facteur {#second-facteur}
Si un utilisateur a perdu à la fois son application d’authentification et ses codes de récupération, il ne peut plus se connecter avec le mot de passe ni désactiver lui-même l’application. Une réinitialisation du mot de passe par e-mail ne l’aide pas, car elle laisse le second facteur en place. L’entrée **Supprimer le second facteur** du menu contextuel supprime, après confirmation, l’application d’authentification et les codes de récupération de cet utilisateur. Ses sessions prennent fin et il reçoit un avis de sécurité par e-mail. Ses passkeys sont conservées. Il se connecte ensuite avec son e-mail et son mot de passe et peut reconfigurer l’application dans la boîte de dialogue [Sécurité de connexion]({{% relref "/intro/settings#securite-connexion" %}}). Assurez-vous par un autre moyen que la demande provient bien de l’utilisateur.
L’entrée n’est pas proposée pour votre propre compte ; vous gérez votre propre second facteur dans la boîte de dialogue **Sécurité de connexion**.
{{% callout note %}}
Si l’unique administrateur d’une instance a perdu l’application et les codes de récupération, personne ne peut déclencher l’entrée pour lui. Le second facteur se supprime alors directement dans la base de données, puis le backend est redémarré, car {{< app short >}} met les utilisateurs en cache. Remplacez `:id` par l’ID de l’utilisateur figurant dans le tableau des utilisateurs.
```sql
START TRANSACTION;
DELETE FROM user_recovery_code WHERE id_user = :id;
DELETE FROM user_totp WHERE id_user = :id;
UPDATE user SET auth_version = auth_version + 1, version = version + 1 WHERE id_user = :id;
COMMIT;
```
{{% /callout %}}
Les secrets des applications d’authentification sont chiffrés dans la base de données avec la clé `JASYPT_ENCRYPTOR_PASSWORD`. Si cette clé est modifiée après la configuration, {{< app short >}} ne peut plus lire les secrets et refuse tout code de l’application comme erroné. Les utilisateurs se connectent alors avec un code de récupération, désactivent l’application avec un second code de récupération et la reconfigurent. Ne modifiez donc pas cette clé à la légère.

## Propositions de modification {#propositions-modification}
{{< app >}} dispose d’un système de propositions de modification qui s’active automatiquement lorsqu’un utilisateur enfreint une limite de données ou de requêtes. Chaque rôle peut être bloqué pour ces limites. En cas d’infraction, une boîte de dialogue s’affiche automatiquement pour l’utilisateur concerné, par laquelle il peut adresser une demande aux administrateurs. L’envoi de cette boîte de dialogue déclenche la proposition de modification.

### Origine des propositions de modification
Les propositions de modification ne naissent pas de demandes manuelles, mais automatiquement à la suite d’infractions :

1. Un utilisateur dépasse une limite configurée (limite de données ou de requêtes).
2. Le système détecte l’infraction et augmente le compteur d’infractions correspondant.
3. Une boîte de dialogue qui explique l’infraction s’affiche automatiquement.
4. Dans cette boîte de dialogue, l’utilisateur peut saisir une justification et demander un déblocage ou une augmentation de limite.
5. L’envoi de la boîte de dialogue transmet la proposition de modification aux administrateurs.

### Types de propositions de modification

**Demande de déblocage** : si un utilisateur a été bloqué en raison de trop nombreuses infractions aux limites de données ou de requêtes, une boîte de dialogue de demande de déblocage s’affiche automatiquement. L’utilisateur peut y justifier pourquoi le blocage devrait être levé. L’administrateur peut alors remettre les compteurs d’infractions à zéro et débloquer l’utilisateur.

**Demande d’augmentation de limite** : si un utilisateur soumis à des limites atteint la limite quotidienne d’un objet d’information, une boîte de dialogue s’affiche automatiquement, par laquelle il peut demander une augmentation de sa limite. L’administrateur peut examiner la demande et adapter la limite ou refuser la demande.

### Déroulement d’une demande d’augmentation de limite
La demande d’augmentation de limite concerne deux rôles d’utilisateur et le système de messages :

```mermaid
sequenceDiagram
    participant U as Utilisateur avec limites
    participant GL as {{< app >}}
    participant A as Administrateur
    participant M as Système de messages
    U->>GL: Limite quotidienne d’un objet d’information atteinte
    GL-->>U: Boîte de dialogue avec formulaire de demande
    U->>GL: Limite quotidienne souhaitée, date de fin et justification
    GL->>A: Proposition de modification de limite (colonne L)
    A->>GL: Examiner, adapter et approuver ou refuser la demande
    GL->>M: Notification de la décision
    M->>U: Message ou e-mail
```

Lorsqu’un utilisateur avec limites atteint la limite quotidienne d’une classe d’information, une boîte de dialogue s’affiche automatiquement. La classe d’information concernée est déjà prédéfinie et ne peut pas être modifiée. L’utilisateur saisit la limite quotidienne souhaitée, une date de fin et une justification, puis envoie la demande. Celle-ci apparaît chez l’administrateur comme proposition de modification de limite, signalée par le symbole de la colonne **L** du tableau des utilisateurs. L’administrateur ouvre la demande dans la ligne dépliée de l’utilisateur, peut adapter la valeur demandée et la date d’expiration avant l’approbation, puis décide de l’approbation ou du refus ; dans les deux cas, l’utilisateur est informé par le [système de messages]({{% relref "/admindata" %}}).

Il existe au plus une limite de ce type par utilisateur et par classe d’information. Une approbation crée une nouvelle limite ou renouvelle la limite existante en mettant à jour la valeur et la date d’expiration ; une limite déjà expirée est ainsi remise en vigueur. Tant qu’une demande est ouverte pour une classe d’information, l’utilisateur ne peut pas en déposer une seconde pour la même classe et reçoit l’indication qu’une demande ouverte existe déjà.

### Affichage dans le tableau des utilisateurs
Lorsque des propositions de modification existent pour un utilisateur, elles sont signalées par des symboles dans le tableau des utilisateurs :
- **U** (colonne) : une proposition de modification de l’utilisateur (demande de déblocage) existe.
- **L** (colonne) : une proposition de modification de limite existe.

Les administrateurs peuvent traiter ces propositions avec des fonctions spéciales et décider de leur approbation ou de leur refus. En cas d’approbation, les compteurs d’infractions sont remis à zéro ou les limites adaptées en conséquence.
