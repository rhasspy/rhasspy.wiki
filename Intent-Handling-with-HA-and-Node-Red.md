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

Put "hermes/intent/#" in the topic input box and then Done  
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