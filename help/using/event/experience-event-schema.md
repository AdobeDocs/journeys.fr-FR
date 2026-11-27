---
product: adobe campaign
title: À propos des schémas ExperienceEvent pour les événements d’orchestration de parcours
description: En savoir plus sur les schémas ExperienceEvent pour les événements d’orchestration de parcours
badge: label="Hérité" type="Informative"
feature: Journeys
role: User
level: Intermediate
exl-id: ffec0d42-8632-4806-97df-da2a2372ca53
product_v2:
  - id: cf67d108-ecf9-4fde-af49-3a3c39083bc8
    internal-label: Journey Orchestration
feature_v2:
  - id: 7de3230f-9523-5ba5-8d5c-2313288b27ef
    internal-label: Journeys
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
source-git-commit: 214d784f146c88c6a0ac4985ddfbf725a416a046
workflow-type: tm+mt
source-wordcount: '787'
ht-degree: 100%
---
# À propos des schémas ExperienceEvent pour les événements [!DNL Journey Orchestration]


>[!CAUTION]
>
>**Vous recherchez Adobe Journey Optimizer** ? Cliquez [ici](https://experienceleague.adobe.com/fr/docs/journey-optimizer/using/ajo-home){target="_blank"} pour consulter la documentation de Journey Optimizer.
>
>
>_Cette documentation se rapporte aux anciens contenus de Journey Orchestration qui ont été remplacés par Journey Optimizer. Pour toute question concernant votre accès à Journey Orchestration ou Journey Optimizer, contactez votre équipe en charge des comptes._



Les événements [!DNL Journey Orchestration] sont des événements d’expérience XDM envoyés à Adobe Experience Platform par l’intermédiaire de l’ingestion en flux continu.

À ce titre, un prérequis important pour la configuration des événements dans [!DNL Journey Orchestration] est de maîtriser le modèle de données d’expérience (ou XDM) d’Adobe Experience Platform et de savoir composer des schémas d’événements d’expérience XDM et diffuser des données au format XDM vers Adobe Experience Platform.

## Schéma requis pour les événements [!DNL Journey Orchestration]

La première étape de la configuration d’un événement pour [!DNL Journey Orchestration] consiste à définir un schéma XDM pour représenter l’événement et à créer un jeu de données pour enregistrer les instances de l’événement dans Adobe Experience Platform. Il n’est pas absolument nécessaire de disposer d’un jeu de données pour vos événements. Cela dit, le fait d’envoyer les événements à un jeu de données spécifique permet de conserver l’historique des événements des personnes pour une consultation et une analyse ultérieures, ce qui est judicieux. Si vous ne disposez pas déjà d’un schéma et d’un jeu de données appropriés pour votre événement, il est possible de réaliser ces deux tâches dans l’interface web d’Adobe Experience Platform.

![](../assets/schema1.png)

Tout schéma XDM utilisé pour les événements [!DNL Journey Orchestration] doit répondre aux exigences suivantes :

* Ce schéma doit être de la classe XDM ExperienceEvent.

  ![](../assets/schema2.png)

* Pour les événements générés par le système, le schéma doit inclure le mixin eventID Orchestration. [!DNL Journey Orchestration] emploie ce champ pour identifier les événements utilisés dans les parcours.

  ![](../assets/schema3.png)

* Déclarez un champ d’identité pour identifier le sujet de l’événement. Si aucune identité n’est spécifiée, un mappage d’identité peut être utilisé. Cela n’est pas recommandé.

  ![](../assets/schema4.png)

* Si vous souhaitez que ces données soient disponibles pour une recherche ultérieure dans un parcours, marquez le schéma et le jeu de données pour ce profil.

  ![](../assets/schema5.png)

  ![](../assets/schema6.png)

* N’hésitez pas à ajouter des champs de données pour recueillir toute autre donnée contextuelle à inclure dans l’événement, comme des informations sur la personne, l’appareil à partir duquel l’événement a été généré, l’emplacement ou toute autre circonstance pertinente liée à l’événement.

  ![](../assets/schema7.png)

  ![](../assets/schema8.png)

## Utilisation des relations de schéma{#leverage_schema_relationships}

Adobe Experience Platform vous permet de définir des relations entre les schémas afin d’utiliser un jeu de données comme table de recherche pour un autre.

Supposons que votre modèle de données de marque dispose d&#39;un schéma qui capture les achats. Vous possédez également un schéma pour le catalogue de produits. Vous pouvez capturer l&#39;identifiant de produit dans le schéma d&#39;achat et utiliser une relation pour rechercher des détails de produit plus complets dans le catalogue de produits. Vous pouvez ainsi créer un segment pour tous les clients qui ont acheté un ordinateur portable, par exemple, sans avoir à répertorier explicitement tous les identifiants d&#39;ordinateur portable ou à capturer tous les détails de produit dans les systèmes transactionnels.

Pour définir une relation, vous devez disposer d&#39;un champ dédié dans le schéma source, dans ce cas le champ d&#39;identifiant de produit dans le schéma d&#39;achat. Ce champ doit faire référence au champ d’identifiant de produit du schéma de destination. Les tables source et de destination doivent être activées pour les profils et le champ commun du schéma de destination doit être défini comme identité principale.

Voici le schéma de catalogue de produits activé pour le profil avec l&#39;identifiant de produit défini comme identité principale.

![](../assets/schema9.png)

Voici le schéma d&#39;achat avec la relation définie dans le champ Identifiant du produit.

![](../assets/schema10.png)

>[!NOTE]
>
>Pour en savoir plus sur les relations de schéma, consultez la [documentation Experience Platform](https://experienceleague.adobe.com/docs/platform-learn/tutorials/schemas/configure-relationships-between-schemas.html?lang=fr).

Dans Journey Orchestration, vous pouvez ensuite exploiter tous les champs des tables liées :

* lors de la configuration d&#39;un événement unitaire, [En savoir plus](../event/experience-event-schema.md#unitary_event_configuration)
* lors de l&#39;utilisation de conditions dans un parcours, [En savoir plus](../event/experience-event-schema.md#journey_conditions_using_event_context)
* dans la personnalisation d&#39;action personnalisée, [En savoir plus](../event/experience-event-schema.md#custom_action_personalization_with_journey_event_context)

### Configuration d&#39;événements unitaires{#unitary_event_configuration}

Les champs de schéma liés sont disponibles dans la configuration d&#39;événements unitaires :

* lorsque vous parcourez les champs du schéma d’événement dans l’écran de configuration de l’événement.
* lors de la définition d&#39;une condition pour les événements générés par le système.

![](../assets/schema11.png)

Les champs liés ne sont pas disponibles :

* dans la formule de clé d’événement.
* dans la condition d&#39;identifiant d&#39;événement (événements basés sur des règles).

Pour savoir comment configurer un événement unitaire, consultez cette [page](../event/about-creating.md).

### Conditions de parcours utilisant le contexte d&#39;événement{#journey_conditions_using_event_context}

Vous pouvez utiliser les données d’une table de recherche liée à un événement utilisé dans un parcours pour la création de conditions (éditeur d’expression).

Ajoutez une condition dans un parcours, modifiez l&#39;expression et développez le nœud d&#39;événement dans l&#39;éditeur d&#39;expression.

![](../assets/schema12.png)

Pour savoir comment définir des conditions de parcours, consultez cette [page](../building-journeys/condition-activity.md).

### Personnalisation des actions avec le contexte d&#39;événement de parcours{#custom_action_personalization_with_journey_event_context}

Les champs liés sont disponibles lors de la configuration des paramètres d&#39;action d&#39;une activité d&#39;action de parcours.

![](../assets/schema13.png)

Pour savoir comment utiliser des actions personnalisées, consultez cette [page](../building-journeys/using-custom-actions.md).

