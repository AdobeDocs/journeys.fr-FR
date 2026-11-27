---
product: adobe campaign
title: Utilisation des scores de fatigue
description: Découvrez comment utiliser les scores de fatigue dans les parcours
product_v2:
  - id: cf67d108-ecf9-4fde-af49-3a3c39083bc8
    internal-label: Journey Orchestration
badge: label="Hérité" type="Informative"
source-git-commit: 214d784f146c88c6a0ac4985ddfbf725a416a046
workflow-type: tm+mt
source-wordcount: '284'
ht-degree: 100%
---

# Utilisation de l’IA dédiée au parcours {#concept_dsh_1ry_wfb}

Ce cas d’utilisation montre comment tirer parti des scores de fatigue pour éviter de trop solliciter les clients dans les parcours.

>[!NOTE]
>
>La fonctionnalité prédictive de score de fatigue n’est disponible que pour les clients qui utilisent le connecteur [Adobe Experience Platform Data Connector](https://experienceleague.adobe.com/docs/campaign-standard/using/integrating-with-adobe-cloud/adobe-experience-platform/data-connector/aep-about-data-connector.html?lang=fr).

## Configuration de l’événement {#section_ptb_ws1_ffb}

Suivez les étapes décrites dans [cette page](../event/about-events.md).

## Configuration de la source de données {#section_o3n_4yy_wfb}

Pour sélectionner les champs de score de fatigue dans la source de données intégrée, procédez comme suit :

1. Dans le volet de menus, sélectionnez **[!UICONTROL Admin]**. Dans la section **[!UICONTROL Sources de données]**, cliquez sur **[!UICONTROL Gérer]**.
1. Sélectionnez la source de données Adobe Experience Platform intégrée.

   ![](../assets/journey23.png)

1. Vérifiez que les champs requis pour votre cas d’utilisation sont sélectionnés.
1. Cliquez sur **[!UICONTROL Ajouter un nouveau groupe de champs]**, sélectionnez le modèle **[!UICONTROL Profils]**, puis ajoutez les champs **[!UICONTROL fatigueLevel]** et **[!UICONTROL fatigueScore]** (au-dessous de _journeyAI > emailScore > fatigue_).

   ![](../assets/journeyuc3_1.png)

1. Cliquez sur **[!UICONTROL Enregistrer]**.

## Création du parcours {#section_uzm_pyy_wfb}

Pour créer, valider et publier le parcours, suivez les étapes décrites dans [cette page](../building-journeys/journey.md).

Dans notre cas d’utilisation, nous employons le champ **[!UICONTROL fatigueLevel]**. Vous pouvez également avoir recours au champ **[!UICONTROL fatigueScore]**.

Pour utiliser le niveau de fatigue dans votre parcours, procédez comme suit :

1. Ajoutez un événement et une condition au parcours.

   ![](../assets/journeyuc2_14.png)

1. Sélectionnez le type **[!UICONTROL Condition de source de données]**, puis cliquez dans le champ **[!UICONTROL Expression]**.

   ![](../assets/journeyuc3_2.png)

1. À l’aide de l’éditeur d’expression simple, recherchez le champ **[!UICONTROL fatigueLevel]** (_ExperiencePlatformDataSource > JourneyAIScores > Profile > journeyAI > emailScore > fatigue_), déposez-le sur la droite et créez la condition suivante : « fatigueLevel est égal à Low ». Cliquez sur **[!UICONTROL OK]**.

   ![](../assets/journeyuc3_3.png)

   L’expression avancée est la suivante :

   ```
   #{ExperiencePlatformDataSource.JourneyAIScores.Profile.journeyAI.emailScore.fatigue.fatigueLevel} == "low"
   ```

1. Dans la condition, créez deux autres chemins pour les niveaux de fatigue moyen et élevé.

   ![](../assets/journeyuc3_4.png)

1. Vous pouvez maintenant ajouter différentes actions pour chaque niveau de fatigue.

   ![](../assets/journeyuc3_5.png)
