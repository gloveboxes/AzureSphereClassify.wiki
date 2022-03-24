# Deploy the predictive maintenance app to Azure Sphere

## Clone the predictive maintenance project

> Clone the *Azure Sphere Predictive Maintenance* project to a directory close to the root directory on your computer. For example, **c:\GitHub**, or **~/**. The reason is that the Azure Sphere build process uses CMake which doesn't support long folder path names.

```bash
git clone --recurse-submodules https://github.com/gloveboxes/AzureSphereClassify
```

## Open the high-level predictive maintenance app in Visual Studio Code

1. Start Visual Studio Code
1. From the Visual Studio Code main menu, select **File**, then select **Open folder**.
1. Navigate to the **AzureSphereClassify** folder you cloned to your computer, then select **classifyHL**, and open.

## Select your Avnet starter kit revision

The default board is the Avnet Starter Kit Rev 1. If this is the board and sensor you're using, then skip to the next step.

If you have an Avnet Starter Kit Rev 2 board then follow these instructions.

1. Open the **CMakeLists.txt** file.
1. Comment out the Avnet Rev 1 board with a **#**.
1. Uncomment the Avnet Rev 2 board by removing the leading **#** character.
1. **Save** the changes.

---

## Configure network and security settings

You need the configuration information saved when you completed the [List your IoT Central network endpoints](./02-Create-an-Azure-IoT-Central-app.md#list-your-iot-central-network-endpoints) 

1. Open the **app_manifest.json** file.
1. Update the **CmdArgs** property with your IoT Central **ID Scope**.
1. Get your Azure Sphere Tenant ID. From a **command prompt**, run the following command.

    ```powershell
    azsphere tenant show-selected -o yaml
    ```

    The output of this command will be similar to the following. The **id** property value is your Azure Sphere Tenant ID.

    ```yaml
    id: 9abc79eb-9999-43ce-9999-fa8888888894
    name: myAzureSphereTenant
    roles:
    - Administrator
    ```

1. Update the **DeviceAuthentication** property with your **Azure Sphere Tenant ID**.
1. Update the **AllowedConnections** property with the IoT Central Application endpoint URLs you copied to Notepad.
1. **Review** your updated manifest_app.json file. It should be similar to the following.

    ```json
    {
      "SchemaVersion": 1,
      "Name": "co2monitor",
      "ComponentId": "25025d2c-66da-4448-bae1-ac26fcdd3627",
      "EntryPoint": "/bin/app",
      "CmdArgs": [ "--ScopeID", "0ne0099999D" ],
      "Capabilities": {
        "SystemEventNotifications": true,
        "SoftwareUpdateDeferral": true,
        "Gpio": [ "$AZURE_CONNECTED_LED", "$BUTTON_B" ],
        "Pwm": [ "$PWM_CLICK_CONTROLLER", "$PWM_RGB_CONTROLLER" ],
        "I2cMaster": [ "$I2C_ISU2" ],
        "Adc": [ "$AVNET_MT3620_SK_ADC_CONTROLLER0" ],
        "AllowedConnections": [
            "global.azure-devices-provisioning.net",
            "iotc-9999bc-3305-99ba-885e-6573fc4cf701.azure-devices.net",
            "iotc-789999fa-8306-4994-b70a-399c46501044.azure-devices.net",
            "iotc-7a099966-a8c1-4f33-b803-bf29998713787.azure-devices.net",
            "iotc-97299997-05ab-4988-8142-e299995acdb7.azure-devices.net",
            "iotc-d099995-7fec-460c-b717-e99999bf4551.azure-devices.net",
            "iotc-789999dd-3bf5-49d7-9e12-f6999991df8c.azure-devices.net",
            "iotc-29999917-7344-49e4-9344-5e0cc9999d9b.azure-devices.net",
            "iotc-99999e59-df2a-41d8-bacd-ebb9999143ab.azure-devices.net",
            "iotc-c0a9999b-d256-4aaf-aa06-e90e999902b3.azure-devices.net",
            "iotc-f9199991-ceb1-4f38-9f1c-13199992570e.azure-devices.net"
        ],
        "DeviceAuthentication": "9abc79eb-9999-43ce-9999-fa8888888894"
      },
      "ApplicationType": "Default"
    }
    ```

---

## Deploying the CO2 monitor to Azure Sphere

Start the app build deploy process.

1. Press <kbd>Ctrl+Shift+P</kbd> to open the Visual Studio Code command palette.
1. Type and select **CMake: Select Variant**, then select **Debug**.
1. Press <kbd>F5</kbd> to build, deploy, and attach the debugger to the CO2 monitor application now running the Azure Sphere device.

### View debugger output

1. Open the Visual Studio Code **Output** tab to view the output from the **Log_Debug** statements in the code.

    > Pro Tip. You can open the output window by using the Visual Studio Code <kbd>Ctrl+K Ctrl+H</kbd> shortcut or selecting the **Output** tab.

1. You will see the device negotiating security, and then it will start sending telemetry to Azure IoT Central.

---

## Expected device behavior

![The image shows a photo in the Azure Sphere with the CO2 sensor and the click buzzer](media/avnet_status_leds.png)

1. The yellow App LED will blink rapidly when the application starts.
1. The App LED will blink on and off while the device connects to IoT Central.
1. When connected to IoT Central, the App LED will flash briefly every 4 seconds.
1. The User LED will most likely turn blue to indicate the recorded CO2 level is below the CO2 alert level.
1. The User LED will turn red if the recorded CO2 level is higher than the CO2 alert level.
1. The BUZZ click will emit a high-pitched sound if the recorded CO2 level is greater than the CO2 alert level. You can press button B to mute the buzzer.

---

## View your device on the IoT Central Dashboard

1. Switch back to the Azure IoT Central web portal.
1. Select **Devices** from the IoT Central sidebar menu.
1. Select the **CO2 Monitor** template.
1. When your device enrolls into IoT Central, you may be prompted to **Refresh** the device list.
1. Select your device, the device details page will open to display the device telemetry.
1. Navigate the **About**, **Overview**, and **Raw data** tabs to familiarize yourself with IoT Central device view.

    ![This image shows the About, Overview and Raw Data tabs](media/iot_central_view_device.png)
