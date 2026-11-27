---
product: adobe campaign
title: notEqualIgnoreCase
description: En savoir plus sur la fonction notEqualIgnoreCase
badge: label="Hérité" type="Informative"
exl-id: d99601cf-2ba8-4150-afa7-df6b8af47bf6
product_v2:
  - id: cf67d108-ecf9-4fde-af49-3a3c39083bc8
    internal-label: Journey Orchestration
source-git-commit: fb1fab0403c7e717d85ead842f3e4df7e34782c4
workflow-type: tm+mt
source-wordcount: '38'
ht-degree: 100%
---
# notEqualIgnoreCase {#notEqualIgnoreCase}

Vérifiez si la chaîne du premier argument est différente de la chaîne du deuxième argument, sans tenir compte de la casse.

## Catégorie

Chaîne

## Syntaxe de la fonction

`notEqualIgnoreCase(<parameters>)`

## Paramètres

* chaîne

## Signature et type renvoyé

`notEqualIgnoreCase(<string>,<string>)`

Renvoie une valeur booléenne.

## Exemple

`notEqualIgnoreCase(@{iOSPushPermissionAllowed.device.model}, "iPad")`
