# Publishing Custom Events with Azure Event Grid

## Objective

Create a custom Azure Event Grid topic with Azure CLI, subscribe a web application viewer endpoint to it, and publish a custom event to validate end-to-end event delivery in East US.

## Resources Created

- Event Grid custom topic `az204-egtopic-153473750`, Basic SKU, Event Grid schema
- App Service plan `viewerhost`, Free F1 tier
- Web app `az204-egsite-153473750` running the Azure Event Grid Viewer
- Event subscription `az204ViewerSub` with a webhook endpoint
- Topic endpoint `https://az204-egtopic-153473750.eastus-1.eventgrid.azure.net/api/events`

## Implementation

### 1. Initialize the environment variables

Set the location, topic name, site name, and site URL variables in Azure Cloud Shell, using a random suffix for unique resource names.

![Initialize variables](images/01-initialize-variables.png)

### 2. Verify the Event Grid provider

Confirmed the `Microsoft.EventGrid` resource provider registration state was Registered.

![Event Grid provider registered](images/02-event-grid-provider-registered.png)

### 3. Create the custom topic

Created the custom topic with `az eventgrid topic create`. The output confirmed the Basic SKU, Event Grid input schema, and succeeded provisioning state.

![Create custom topic](images/03-create-custom-topic.png)

### 4. Deploy the event viewer web app

Deployed the Azure Event Grid Viewer web app and the `viewerhost` App Service plan with an ARM template deployment.

![Deploy event viewer](images/04-deploy-event-viewer.png)

### 5. Retrieve the web app URL

Displayed the provisioned web app URL from the environment variables.

![Retrieve web app URL](images/05-retrieve-web-app-url.png)

### 6. Open the event viewer

Opened the Azure Event Grid Viewer in a browser and confirmed the endpoint was reachable before subscribing it to the topic.

![Event Grid viewer](images/06-event-grid-viewer.png)

### 7. Create the event subscription

Subscribed the viewer webhook endpoint to the custom topic as `az204ViewerSub` with `az eventgrid event-subscription create`.

![Create event subscription](images/07-create-event-subscription.png)

### 8. Confirm the subscription validation event

The viewer received the `Microsoft.EventGrid.SubscriptionValidationEvent` handshake, confirming the subscription endpoint was validated.

![Subscription validation event](images/08-subscription-validation-event.png)

### 9. Retrieve the topic endpoint and key

Queried the topic endpoint and access key needed to publish events over HTTP POST.

![Retrieve topic endpoint and key](images/09-retrieve-topic-endpoint-key.png)

### 10. Define the event payload

Built a JSON event array with event type `recordInserted`, subject `myapp/vehicles/motorcycles`, and Contoso Northwind data.

![Define event payload](images/10-define-event-payload.png)

### 11. Publish the custom event

Sent the event to the topic endpoint with `curl`, passing the SAS key in the `aeg-sas-key` header.

![Publish custom event](images/11-publish-custom-event.png)

### 12. Review the deployed resources

Reviewed the resource group to confirm the App Service, Event Grid topic, and App Service plan were created in East US.

![Resource group resources](images/12-resource-group-resources.png)

## Validation

Refreshed the Azure Event Grid Viewer and confirmed the published `recordInserted` event for subject `myapp/vehicles/motorcycles` was received and displayed with its full payload.

![Verify published event](images/13-verify-published-event.png)

## Key Learnings

- Registering the Microsoft.EventGrid resource provider
- Creating a custom Event Grid topic with Azure CLI
- Deploying a webhook viewer endpoint with an ARM template
- Event subscriptions and the subscription validation handshake
- Publishing custom events with an SAS key over HTTP POST
