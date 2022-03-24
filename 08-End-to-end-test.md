# Predictive maintenance end-to-end test

Now it's time to test the end-to-end solution.

1. With the Azure Sphere device, generate a gesture. This will initiate the following sequence of events.

1. The TinyML model running on the real-time core will generate a fault prediction and send a message to the predictive maintenance app running on the high-level core.
1. The predictive maintenance app running on the high-level core will then update the Azure IoT Central *FaultPrediction** property.
1. Azure IoT Central will export the updated property to the Azure Logic app.
1. The Azure Logic app will run the workflow and send a message to a Microsoft Teams channel.
1. A service person will be dispatched to fix the HVAC system.
1. Result, happy customer and efficient operations :)

![The image shows the maintenance message in Microsoft Teams](media/microsoft_teams_predictive_maintenance_channel.png)

---

## FINISHED
