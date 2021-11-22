If you are already familiar with Node Red, it might be a good idea to integrate Node Red with Rhasspy.
Node Red is also a good option if you want to have Home Assistant and Rhasspy less integrated with eachother.

There are several ways for connecting to Rhasspy with Node Red, like websockets, but this example will use MQTT because we want to connect Rhasspy with Home Assistant leveraging the power of Node Red.

### Install Node Red Add-on
If you already have a Node Red server setup somewhere, be sure to add the Home Assistant nodes. These are already in the Home Assistant Add-on.
Assuming you do not have already have a Node Red server, you can find more about the installing of this add-on [here](https://github.com/hassio-addons/addon-node-red)  

After installing, open the webUI and an empty flow page will appear, or if you already have a flow you can create a new one.

### Add MQTT node and a new broker connection
Give the flow a good name by double clicking the name in the tab.  
On the left side of the screen, scroll down to the "network" accordion menu and drag the "MQTT in" node to the flow. Double click it to bring up the properties dialogue and click the small pencil to add a new broker.  
Fill in the ip adres of your Home Assistant in de host input box on the "Connection" tab and on the Security tab fill the credentials you created in the [Connect Rhasspy and Home Assistant](https://github.com/rhasspy/rhasspy/wiki/Connect-Rhasspy-and-Home-Assistant) step.  
Click ADD to add the broker  
![](https://github.com/rhasspy/rhasspy/blob/master/docs/img/wiki-add-broker.png)

Put "hermes/intent/#" in the topic input box and be sure to select "a Parsed JSON Object" as Output.  
Then click Done  
![](https://github.com/rhasspy/rhasspy/blob/master/docs/img/wiki-add-topic.png)

### Using subflows
For a better overview of all the logic, the various nodes can be grouped together in subflows. That makes them reusable and the main flow will be less cluttered with all kinds of nodes.
If you want to read more about subflows, have a look at the [documentation](https://nodered.org/docs/user-guide/editor/workspace/subflows)  

### Get the sessionId
The first thing always needed to let Rhasspy know an intent is handled, is to publish a message with the sessionId to `hermes/dialogueManager/endSession`  
We are going to use subflows, so the first thing added is a "change" node to set the global.sessionId so it can be used everywhere.  
In the left accordion menu, look for the "Change" node and add it the flow. Drag a link from the MQTT-in node to the Change Node.  
Double click to open the properties and set the `global.sessionId` to `msg.payload.sessionId`  
![](https://github.com/rhasspy/rhasspy/blob/master/docs/img/wiki-set-sessionid.png)  

Click "Deploy" to save the flow

### Add subflow for further processing
When using Rhasspy, chances are that you want to handle multiple intents. This example only uses ChangeLightState, but preparations are made to easily add more intents.  
For this functionality the "Switch" node is used, so find it in the left menu and drag it to the flow. Connect the Change node and the Switch node  
Double click the switch node to bring up the properties editor and give it a name (FindIntent).  
Set the property box to `payload.intent.intentName` and in the box below add "ChangeLightState"  
![](https://github.com/rhasspy/rhasspy/blob/master/docs/img/wiki-findintent.png)  

These three nodes will be the first subflow, select all nodes and from the topright hamburger menu choose **Subflows->Selection to subflow**  
![](https://github.com/rhasspy/rhasspy/blob/master/docs/img/wiki-add-subflow.png)

The nodes will collapse to one subflow node, double click it and then click on the "edit subflow template" button to drive into the first subflow.  

Now some outputs need to be added to the subflow.  
On the top there are buttons behind the "output" label. For each intent an output must be added, at this point there is only one so add one output.  
When adding more intents, you can simple add another switch the FindIntent node, add an extra output and connect them.  
![](https://github.com/rhasspy/rhasspy/blob/master/docs/img/wiki-add-output.png)  

Click "Deploy" to save the flow  

You can close the subflow or switch to the main flow tab, a new connection to the right can be seen on the subflow just created.

### End the Session subflow
Another flow we always need to respond to Rhasspy is a flow which takes a plain-text as input and publishes that text, together with the global sessionId, to Rhasspy.  
To do this, choose **Subflows->Add subflow** in the topright hamburger menu and drag a "template" and a "mqtt out" node to the flow.  
Check the "1" next to the input and connect all nodes. The input to the template in and the template out to the mqtt node.  
Double click the template node and add `{"sessionId" : "{{global.sessionId}}","text": "{{payload}}"}` in the Template text-area field.  
Enter the properties for the MQTT out node and choose the already added broker. Set the topic to `hermes/dialogueManager/endSession`  
![](https://github.com/rhasspy/rhasspy/blob/master/docs/img/wiki-endsession-sublow.png)  
With these two nodes, a textual message coming from the input will be transformed to text and together with the global sessionId, will be publish to Rhasspy on the endSession topic. That way Rhasspy know the intent is handled and speech must be generated.  

Click "Deploy" to save the flow and go back to the main flow.  

The newly created sublow and the sublow created earlier are now available in the left accordion menu under "sublows"  
Drag the endSession sublfow to the main flow, we have now a standard input flow listening to the intents and a standard output flow publishing the sessionId and a text back to Rhasspy.  
![](https://github.com/rhasspy/rhasspy/blob/master/docs/img/wiki-new-subflows.png)

The text is still empty, so we are going to create a subflow for the ChangeLightState intent.

### Sublow for ChangeLightState 
To create a subflow for an intent, choose **Subflows->Add subflow** in the topright hamburger menu. Double click on the flow tab to rename it.  
In the case "ChangeLightState"  
Set the inputs to 1, this will add an input node. Also add one output node by clicking the "+" sign behind the output label.  
Open up the "home assistant" node tab and drag a "call service" node to the flow. Double click the properties to set a server.  
You can add a server in the base URL, but assuming you have Node Red installed as an add-on, tick the "I Use The Home Assistant Add-On" checkbox and click "Add".  




