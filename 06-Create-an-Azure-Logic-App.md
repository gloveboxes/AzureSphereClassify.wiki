# Create an Azure Logic App

This exercise assumes you have access to an Azure subscription. If not, you can create a [free trial Azure subscription](https://azure.microsoft.com/free/). If you are a student, you can create a [free trial student Azure subscription](https://azure.microsoft.com/free/students/), no credit card is required.

1. Sign in to the [Azure web portal](portal.azure.com).
1. From the **Search resources, services, and docs** textbox, search for **logic apps**.
1. Select **Logic apps** from the list of services.
1. Select **+ Add**.
1. As appropriate, select or create a new resource group.
1. Name your Logic app. It must be a globally unique name.
1. Select the closest region.
1. Select the **Consumption** plan type.
1. Select **Create and review**.
1. Select **Create**.

Azure will now deploy your Logic App, this will take about 1 minute.

1. When the Logic app has been deployed, select **Go to resource**.
1. Select the **Workflows** from the Logic app sidebar menu.
1. Select **+ Add**.
1. Name the workflow **PredictiveMaintenance**.
1. Select **Stateless**.
1. Select **Create**.
1. Select the newly created **PredictiveMaintenance** workflow.
1. Select **Get started**, this will start the workflow designer.

---

## Design a workflow

1. From **Search connectors and triggers**, type **request**.
1. Select **Request**
1. Select the**HTTP request**.
1. Select **Use sample payload to generate schema**.
1. Paste the following sample payload.

    ```json
    {
        "enqueuedTime": "2022-03-24T05:31:59.354Z",
        "enrichments": {
            "ContactName": "Jo Bloggs",
            "ContactNumber": 556565656,
            "DeviceDescription": "Contoso HVAC Model B Rev 1.1",
            "DeviceLocation": "Sydney Townhall",
            "DeviceName": "HVAC System (Mayor's office)",
            "FaultPrediction": "rattle"
        }
    }
    ```

1. Select **Save**

---

## Save the HTTP POST URL

The HTTP POST URL is generated when you save the workflow.

1. Copy and paste the generated somewhere safe as you will need it when you connect IoT Central to the Logic app.

    ![The image shows the generated HTTP POST URL ](media/logic_app_http_post_url.png)

---

## Create a post to Microsoft Teams operation

1. From the workflow designer, select **+** to add a new action.
1. Select **Add an action**.
1. Select **Choose an operation**.
1. From **Search connections and actions**, type **Microsoft Teams**.
1. Select the **Azure** tab in the search results.

    ![The image shows how to search for Microsoft Teams](media/logic_apps_search_teams.png)

1. Select **Microsoft Teams**.
1. From the list of **Actions**, select **Post message in chat or channel**.
1. Sign in to create a connection to Microsoft Teams.
1. When the Microsoft Teams connection has been created, select **Channel** from the **Post in** selection.
1. Select the **Predictive Maintenance** team from the **Team** selection.
1. Select **General** from the **Channel** selection.
1. Paste the following text into **Add message**. This adds message text as well as dynamic content

    ```text
    HVAC Maintenance Alert

    Fault prediction: @{triggerBody()?['enrichments']?['FaultPrediction']}

    HVAC Details

    HVAC ID: @{triggerBody()?['enrichments']?['DeviceName']}
    HVAC Description: @{triggerBody()?['enrichments']?['DeviceDescription']}

    Custom contact details

    Contact name: @{triggerBody()?['enrichments']?['ContactName']}
    Contact number: @{triggerBody()?['enrichments']?['ContactNumber']}
    Location: @{triggerBody()?['enrichments']?['DeviceLocation']}
    ```

1. Select **Save**, to save the workflow.
