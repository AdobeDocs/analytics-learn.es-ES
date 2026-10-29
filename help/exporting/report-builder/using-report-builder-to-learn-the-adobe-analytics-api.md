---
title: Uso de Report Builder para conocer la API de Adobe Analytics
description: Report Builder es algo que todos conocemos y amamos. ¿Y si les dijera que podrían usar lo que saben sobre Report Builder para avanzar aún más en sus habilidades con Adobe Analytics? En este vídeo, explicaremos cómo realizar solicitudes de Report Builder de depuración y cómo utilizarlas para aprender a crear sus propias consultas de API de Analytics.
feature: Report Builder
topics: null
activity: use
doc-type: feature video
team: Technical Marketing
kt: 2345
role: User
level: Intermediate
exl-id: 8b8e0dac-2498-4fba-ba4b-585b309ae1fd
TQID: https://experienceleague.adobe.com/CnzT7nd58cibYkdt7hfAwgMF4kJR3clcTZYbditrsaM
product_v2:
  - id: e55547f1-a1ff-40c6-8978-026e40ab7fa4
    internal-label: Analytics
feature_v2:
  - id: b069d60e-95f3-44d6-95a8-ddc862a4bc38
    internal-label: Reports
  - id: b3f03848-ae12-48b2-8aab-cad18567eb32
    internal-label: Metrics
  - id: fd307ce7-56f5-4ee3-af68-a7833ff6e85e
    internal-label: API
subfeature_v2:
  - id: ac8a38fa-dec3-4581-8f64-178fde9f64e8
    internal-label: Report Builder
  - id: f836f655-eebe-4b76-82bc-697955ec1ce3
    internal-label: Calculated Metrics
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
topic_v2:
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
source-git-commit: 677e5a22dab92be7ff021c8410525b9091975aef
workflow-type: tm+mt
source-wordcount: 279
ht-degree: 100%

---

# Uso de [!UICONTROL Report Builder] para conocer la API de Adobe Analytics {#using-report-builder-to-learn-the-adobe-analytics-api}

[!UICONTROL Report Builder] es algo que todos conocemos y amamos. ¿Y si les dijera que podrían usar lo que saben sobre [!UICONTROL Report Builder] para avanzar aún más en sus habilidades con Adobe Analytics? En este vídeo, explicaremos cómo realizar solicitudes de [!UICONTROL Report Builder] de depuración y utilizarlas para aprender a crear sus propias consultas de [!DNL Analytics] API.

>[!VIDEO](https://video.tv.adobe.com/v/25442/?quality=12&learn=on)

**ACTUALIZACIÓN**: [!UICONTROL Report Builder] ha actualizado el modo en que solicita los datos ligeramente. Puede seguir utilizando el enfoque de este vídeo, pero la información será ligeramente diferente en un depurador.

En un depurador:

1 - Busque api5.omniture.com. El número puede variar de 1 a 5 según el centro de datos.

2 - Vaya a la pestaña [!UICONTROL Solicitud].

3 - Busque [!DNL Report.Queue] en la solicitud.

También hay un método alternativo para depurar solicitudes como esta, y funciona igual de bien. Puede activar el inicio de sesión de [!UICONTROL Report Builder] desde el menú [!UICONTROL Opciones] y se registrará la misma información que haría un depurador. Los registros se encuentran en [!UICONTROL Documentos] > [!UICONTROL ReportBuilderLogs] y se organizarán por día. Puede buscar en el archivo Report.Queue para encontrar cada una de sus solicitudes. Los registros también ayudan a solucionar cualquier problema.

Para obtener más información acerca de esta funcionalidad, consulte la [documentación](https://www.adobe.io/).
