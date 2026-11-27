---
title: Liste des champs d’évènement d’étape
description: Liste des champs d’évènement d’étape
badge: label="Hérité" type="Informative"
feature: Journeys
topic: Content Management
role: User
level: Intermediate
exl-id: b7568080-b88c-415c-9d3f-cc1361664838
source-git-commit: 214d784f146c88c6a0ac4985ddfbf725a416a046
workflow-type: tm+mt
source-wordcount: '361'
ht-degree: 100%
---
# Liste des champs d’événement d’étape {#sharing-field-list}


>[!CAUTION]
>
>**Vous recherchez Adobe Journey Optimizer** ? Cliquez [ici](https://experienceleague.adobe.com/fr/docs/journey-optimizer/using/ajo-home){target="_blank"} pour consulter la documentation de Journey Optimizer.
>
>
>_Cette documentation se rapporte aux anciens contenus de Journey Orchestration qui ont été remplacés par Journey Optimizer. Pour toute question concernant votre accès à Journey Orchestration ou Journey Optimizer, contactez votre équipe en charge des comptes._


Les champs d’évènement d’étape sont organisés par catégorie.

* Champs d’informations de débogage
* Champs de parcours
* Champs de profil
* Champs d’évènement de service

## debugInfo

| Nom du champ | Type | Description |
|---|---|------------|
| requestId | Chaîne | ID de requête utilisé par l’orchestration de parcours pour suivre le flux d’une requête. |

## parcours

Ce groupe de champs est utilisé dans le schéma du parcours (en relation avec journeyStepEvent). Il contient les champs suivants :

| Nom du champ | Type | Description |
|---|---|------------|
| Identifiant | Chaîne | Identifiant du parcours donné |
| VersionID | Chaîne | Identifiant de la version du parcours. Cet identifiant représente l’identité d’un parcours. |
| nom | Chaîne | Nom du parcours |
| description | Chaîne | Description du parcours |
| version | Chaîne | Version, représentée sous la forme `major`.`minor` |

## profil

Ce groupe de champs est spécifique à journeyStepEvent : cet événement est en relation avec le parcours, et ne dispose pas de l&#39;identityMap décrivant l&#39;identité du profil, le cas échéant.

Pour journeyStepEvent, nous devons également ajouter des champs liés à l’identité :

| Nom du champ | Type | Description |
|---|---|------------|
| Identifiant | Chaîne | L’identifiant de profil identifie le profil envoyé/utilisé dans un parcours. Par exemple : foo@adobe.com. |
| espace de noms | Chaîne | Ce champ décrit l’espace de noms référencé par le profil utilisé dans le parcours. Par exemple : E-mail, ECID |

## serviceEvents

Ce mixin contient tous les champs correspondant à une tâche d’exportation de profil.

| Nom du champ | Type | Description |
|---|---|------------|
| Identifiant | Chaîne | L’identifiant de la tâche d’exportation de segments déclenchée. |
| statut | Chaîne | Statut de la tâche d’exportation de segments : en file d’attente, commencé, terminé |
| exportCountTotal | Nombre entier | Valeur maximale possible de la tâche d’exportation de segments |
| exportCountRealized | Nombre entier | Le nombre réel de segments exportés par la tâche. |
| exportCountFailed | Nombre entier | Le nombre de segments ayant échoué lors de l’exportation via la tâche. |
| exportSegmentID | Chaîne | Identifiant du segment en cours d’export |
| eventType | Chaîne | Type d’événement indiquant s’il s’agit d’un événement d’erreur ou d’un événement d’information : Info, Erreur |
| eventCode | Chaîne | Le code d’erreur indiquant la raison eventType correspondant |

## stepEvents

Cette catégorie contient les champs d’évènement d’étape d’origine. Reportez-vous à cette [section](../building-journeys/sharing-legacy-fields.md).
