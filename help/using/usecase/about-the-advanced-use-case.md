---
product: adobe campaign
title: À propos du cas d’utilisation avancé
description: En savoir plus sur le cas d’utilisation avancé du parcours
badge: label="Hérité" type="Informative"
feature: Journeys
role: User
level: Intermediate
exl-id: 43435aee-572d-4db2-88d5-6124ce074285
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
source-wordcount: '483'
ht-degree: 100%
---
# À propos du cas d’utilisation avancé{#concept_vzy_ncy_w2b}


>[!CAUTION]
>
>**Vous recherchez Adobe Journey Optimizer** ? Cliquez [ici](https://experienceleague.adobe.com/fr/docs/journey-optimizer/using/ajo-home){target="_blank"} pour consulter la documentation de Journey Optimizer.
>
>
>_Cette documentation se rapporte aux anciens contenus de Journey Orchestration qui ont été remplacés par Journey Optimizer. Pour toute question concernant votre accès à Journey Orchestration ou Journey Optimizer, contactez votre équipe en charge des comptes._


## Rôle {#purpose}

Prenons l’exemple d’une marque hôtelière appelée Marlton. Dans ces hôtels, des appareils de balises ont été positionnés à proximité de tous les espaces stratégiques : hall, étages, restaurant, salle de fitness, piscine, etc.

>[!NOTE]
>
>Dans ce cas d’utilisation, nous employons Adobe Campaign Standard pour envoyer des messages.

Nous allons voir comment envoyer en temps réel des messages personnalisés aux clients lorsqu’ils se rapprochent d’une balise spécifique.

Tout d’abord, nous voulons envoyer un message dès qu’une personne entre dans un hôtel Marlton. Ce message ne sera envoyé que si la personne n’a reçu aucune communication de notre part au cours des dernières 24 heures.

Nous vérifions ensuite deux conditions :

* Si cette personne n’est pas membre du programme de fidélité, nous lui envoyons un e-mail pour lui proposer de s’y abonner.
* Si cette personne est déjà membre du programme de fidélité, nous vérifions si elle a réservé une chambre :
  * Si ce n’est pas le cas, nous lui envoyons une notification push avec les tarifs des chambres.
  * Si elle a réservé une chambre, nous lui envoyons une notification push de bienvenue. En outre, si cette personne accède au restaurant dans les 6 heures qui suivent, nous lui envoyons une notification push avec une remise sur un repas.

![](../assets/journeyuc2_29.png)

Dans ce cas pratique, nous devrons créer deux événements (voir [cette page](../usecase/configuring-the-events.md)) :

* L’événement de balise de hall d’entrée qui sera envoyé au système lorsqu’un client entre dans l’hôtel.
* L’événement de balise de restaurant qui sera envoyé au système lorsqu’un client entre dans le restaurant.

Nous devrons configurer une connexion à deux sources de données (voir [cette page](../usecase/configuring-the-data-sources.md)) :

* La source de données Adobe Experience Platform intégrée, pour récupérer les informations de nos deux conditions (appartenance au programme de fidélité et date du dernier contact) ainsi que les informations de personnalisation du message.
* Le système de réservation de l’hôtel, pour récupérer les informations sur le statut de la réservation.

## Prérequis {#prerequisites}

Pour notre cas d’utilisation, nous avons conçu trois modèles de messages transactionnels Adobe Campaign Standard. Nous utilisons des modèles de messages transactionnels basés sur un événement. Voir cette [page](https://experienceleague.adobe.com/docs/campaign-standard/using/communication-channels/transactional-messaging/getting-started-with-transactional-msg.html?lang=fr).

Adobe Campaign Standard est configuré pour envoyer des e-mails et des notifications push.

L’Experience Cloud ID est utilisé comme clé pour identifier le client dans le système de réservation de l’hôtel.

Lorsque des clients sont détectés à proximité d’une balise, les événements sont envoyés à partir de leur téléphone mobile. Vous devez concevoir une application mobile pour envoyer les événements du téléphone mobile du client ou de la cliente vers le Mobile SDK.

Le champ personnalisé Loyalty member (Membre du programme de fidélité) a été ajouté dans XDM pour notre ID d’organisation spécifique.
