# Use Machine Learning and Azure Sphere for predictive maintenance

The complete *end-to-end* documentation is provided on this wiki. Refer to the *table of contents* found on the *right hand side* of this page.

## Watch the 10 minute end-to-end demo

[![The image is the youtube thumbnail for the intro video](media/predictive_maintenace_youtube.png)](https://youtu.be/62XKxzRld28)

## Introduction

The HVAC system was chosen for the scenario as they are familiar systems found in our homes and workplaces. An HVAC system is a Heating Ventilation, Air Conditioning Unit. Refer to the [Heating, ventilation, and air conditioning](https://en.wikipedia.org/wiki/Heating,_ventilation,_and_air_conditioning) wikipedia article for more information.

The Avnet Azure Sphere Starter Kit will act as an HVAC monitoring system, it includes several useful sensors including an accelerometer that will be used to feed a TinyML predictive maintenance model to determine if the HVAC system requires maintenance.

![HVAC System](https://upload.wikimedia.org/wikipedia/commons/9/90/Rooftop_Packaged_Units.JPG)

## Predictive maintenance solution architecture

![This image shows the predictive maintenance solution architecture](media/predictive_maintenance_solution_architecture.png)

### Solution architecture in detail

1. The TinyML *movement classification* model runs on one of the Azure Sphere's real-time cores.
    * The TinyML model has been trained to classify movement from an accelerometer. If movement is classified outside of the HVAC normal operating mode, then a predicted fault message is sent to the Predictive maintenance custom app running on the high-level core.
    * The TinyML model was built using [Edge Impulse](https://www.edgeimpulse.com/) and exported to run ML inferences on the Azure Sphere device.
    * The MEMs (Micro Electro-Mechanical System) sensors built into the [Avnet Azure Sphere Starter Kit](https://www.avnet.com/wps/portal/us/products/avnet-boards/avnet-board-families/ms-azure-sphere/) includes an accelerometer.

    ![The image shows the Avnet Azure Sphere device](media/AzureSphereKit.jpg)

1. The HVAC *predictive maintenance classify* app runs on the high-level A7 core.
    * When the high-level custom app receives a *predicted fault* message from the real-time core TinyML model it will update the *predicted fault* property state in Iot Central.
1. IoT Central predictive maintenance app
    * An [Azure IoT Central](https://azure.microsoft.com/services/iot-central/) app is created to display the current *predictive maintenance* state of the HVAC system.
    * The IoT Central app exports the *predicted fault* to an Azure Logic App.

    ![This image shows the device template for predictive maintenance](media/iot_central_predictive_maintenance_app.png)
1. Azure IoT Logic App
    * The [Azure Logic App](https://docs.microsoft.com/azure/logic-apps/) listens out for HTTP requests from IoT Central.
    * When a request is received, a workflow is started.
    * The workflow posts a maintenance request to a Microsoft Teams channel.

    ![This image shows the Azure Logic App workflow](media/logic_app_predictive_maintenance.png)
1. Microsoft Teams
    A *maintenance request* is posted in [Microsoft Teams](https://www.microsoft.com/microsoft-teams), including all the relevant information for a maintenance service request.
    ![This image shows predictive maintenance request in Microsoft teams](media/microsoft_teams_predictive_maintenance_channel.png)
