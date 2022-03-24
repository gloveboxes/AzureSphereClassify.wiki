# Customize your Azure IoT Central app

Customize your IoT Central app to display the predictive maintenance properties published by the Azure Sphere app.

## Open the Azure IoT Central

1. Go to [Azure IoT Central](https://azure.microsoft.com/services/iot-central?azure-portal=true).

## Create a device template

1. From the left pane, select **Device templates**.
1. Select **+New**.
1. Select **IoT device**.
1. Select **Next:Customize**.
1. Name your device template **Predictive Maintenance**.
1. Select **Next:review**.
1. Select **Create**.

## Create a model

1. Select **Custom model**
1. Select **+ Add capability**.
1. Create a capability as follows:
    - Display name: **Fault Prediction**.
    - Name: **FaultPrediction**.
    - Capability type: **Property**.
    - Expand the capability dialogue, and select schema **string**.

    ![The image shows how to add capabilities](media/iot_central_add_capability.png)

1. Repeat this process adding the following capabilities.

    | Display name | Name | Capability type | Schema |
    |--------------|------|-----------------|--------|
    | Software Version | SoftwareVersion | Property | string |
    | Startup Utc | StartupUtc | Property | string |

1. Select **Save**.

## Create cloud properties

Cloud properties are used to provide additional *metadata* about a device.

1. Select the model **Cloud properties** tab.

    ![The image shows the cloud properties tab](media/iot_central_cloud_properties.png)

1. Select **+ Add cloud property**.
1. Create a cloud property as follows:
    - Display name: **Contact Name**.
    - Name: **ContactName**.
    - Expand the property dialogue, and select schema **string**.
1. Repeat this process adding the following cloud properties.

    | Display name | Name | Schema |
    |--------------|------|-----------------|--------|
    | Contact Number | ContactNumber |  string |
    | Device Location | DeviceLocation | string |
    | Device description | DeviceDescription | string |

    ![The image shows all the added cloud properties](media/iot_central_add_cloud_properties.png)

1. Select **Save**.

## Add a property view

1. On the left pane, select **Views**, and then select the **Editing device and cloud data** tile.

    ![The image shows how to select views](media/iot-central-view-properties-create.png)

    <!-- :::image type="content" source="../media/iot-central-view-properties-create.png" alt-text="Screenshot that shows the tile for editing device and cloud data."::: -->

### Add properties

1. Name the form **HVAC system**.
1. Select 2 column layout.
1. Expand **Properties**.
1. Select all of the properties.
1. Select **Add section**.
1. Drag the newly added section in column 2 to column 1

### Add cloud properties

1. Expand **Cloud properties**.
1. Select all of the cloud properties.
1. Select **Add section**.

### Save properties view

The completed properties form should look like the following screenshot.

![This image shows the completed properties form](media/iot_central_properties_view.png)

1. Select **Save**.
1. Select **Back**.

### Publish the template

To publish the template to the Azure IoT Central application, select the **Publish** button.

![The image shows how to select publish](media/iot-central-template-publish.png)

<!-- :::image type="content" source="../media/iot-central-template-publish.png" alt-text="Screenshot of the pane for customizing an interface, with the Publish button."::: -->

<!-- ## View your Altair emulator device

1. On the left pane, select **Devices**, select the **Climate monitor** template and then select your device.

1. To explore the device views, select the various tabs.

    ![The image shows the IoT Central device tab](media/iot-central-device-tabs.png)

    :::image type="content" source="../media/iot-central-device-tabs.png" alt-text="Screenshot that highlights the available tabs for customizing your device properties."::: -->
