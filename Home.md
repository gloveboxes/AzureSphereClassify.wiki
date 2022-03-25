# Predictive maintenance with TinyML and Azure Sphere

This wiki provides end-to-end documentation for the solution. Refer to the table of contents found on the right-hand side of this page.

## Watch the 10-minute end-to-end demonstration

[![The image is the youtube thumbnail for the intro video](media/predictive_maintenace_youtube.png)](https://youtu.be/62XKxzRld28)

## Introduction

HVAC ([Heating, ventilation, and air conditioning](https://en.wikipedia.org/wiki/Heating,_ventilation,_and_air_conditioning)) units regulate our home and workplace environments. HVAC systems are ideal candidates for predictive maintenance, as they require regular costly maintenance.

![HVAC System](https://upload.wikimedia.org/wikipedia/commons/9/90/Rooftop_Packaged_Units.JPG)

The [Avnet Azure Sphere Starter Kit](https://www.avnet.com/wps/portal/us/products/avnet-boards/avnet-board-families/ms-azure-sphere/) will act as an HVAC monitoring system. The starter kit includes an accelerometer used for predictive maintenance and provides a data stream for TinyML inference.

![The image shows the Avnet Azure Sphere device](media/AzureSphereKit.jpg)

## Predictive maintenance solution architecture

![This image shows the predictive maintenance solution architecture](media/predictive_maintenance_solution_architecture.png)

### Solution architecture in detail

1. The TinyML *movement classification* model runs on one of the Azure Sphere's real-time cores.
    * Movement is classified using a TinyML (Tensorflow Lite) model. If a fault is detected, a message is sent to the predictive maintenance app running on the Azure Sphere high-level core.
    * The TinyML model was [trained using Edge Impulse](./09-Training-a-TinyML-model). The TinyML model was exported from Edge Impulse and included in the Azure Sphere real-time app for local machine learning inference.
1. The HVAC *predictive maintenance* app runs on the high-level A7 core.
    * The predictive maintenance app updates IoT Central when a fault is detected.
1. IoT Central predictive maintenance app
    * The [Azure IoT Central](https://azure.microsoft.com/services/iot-central/) app displays the current *predictive maintenance* state of the HVAC system.
    * The IoT Central app exports the *predicted fault* to an Azure Logic App.

    ![This image shows the device template for predictive maintenance](media/iot_central_predictive_maintenance_app.png)
1. Azure IoT Logic App
    * The [Azure Logic App](https://docs.microsoft.com/azure/logic-apps/) workflow listens for HTTP requests from IoT Central.
    * The workflow posts maintenance requests to a Microsoft Teams channel.

    ![This image shows the Azure Logic App workflow](media/logic_app_predictive_maintenance.png)
1. Microsoft Teams
    A *maintenance request* is posted in [Microsoft Teams](https://www.microsoft.com/microsoft-teams), including all the relevant information for a maintenance service request.
    ![This image shows predictive maintenance request in Microsoft teams](media/microsoft_teams_predictive_maintenance_channel.png)
