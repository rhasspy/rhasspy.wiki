If you are already familiar with Node Red, it might be a good idea to integrate Node Red with Rhasspy.
Node Red is also a good option if you want to have Home Assistant and Rhasspy less integrated with each other.

There are several ways for connecting to Rhasspy with Node Red, like websockets, but this example will use MQTT.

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
Drag two function nodes and a template node to the flow as well, those will be used to get the slots and generate a text to the output.  

Double click a Function node an write or copy this code
<pre>
for (var i in msg.payload.slots) {
    slot = msg.payload.slots[i]
    if (slot.slotName == "name") {
        msg.payload.name = slot.value.value
        msg.payload.entity = slot.value.value.replace(" ", "_")
        break
    }
}
return msg
</pre>
It loops through the slots and sets the properties name and entity on the payload.
The entity is almost the same as the name, but replaces spaces with an underscore. The reason behind that is that Home Assistant does not allow spaces in entity names.  
We need the name as well, because is it used in the text response.

Double click the other Function node and put this in there:
<pre>for (var i in msg.payload.slots) {
    slot = msg.payload.slots[i]
    if (slot.slotName == "state") {
        msg.payload.state = slot.value.value
        break
    }
}
return msg
</pre>
This node only sets the state as property on the payload.

Connect the nodes like this:  
![](https://github.com/rhasspy/rhasspy/blob/master/docs/img/wiki-nodered-changelightstate.png)

Now the service call node can be completed. 
Use `turn_{{payload.state}}` as Service and `light.{{payload.entity}}` as Entity Id. Set the domain to `light`  
![](https://github.com/rhasspy/rhasspy/blob/master/docs/img/wiki-nodered-servicecall.png)

The last step before the subflow is finished, it to open the properties of the template node and adding `Ok, {{payload.name}} has been turned {{payload.state}}` and be sure to set the Output to "plain text".  
That is going to be the response Rhasspy is going to speak.  

Click on "Deploy" to save the flow and then return to the main flow.  

### Connecting it all
Drag the newly created subflow "ChangeLightState" between the two already existing node and connect them.  
The end result should look like this:
![](https://github.com/rhasspy/rhasspy/blob/master/docs/img/wiki-nodered-result.png)

### Expand the flows
Whenever a new intent is needed, simply add a switch in the "IntentRecognition" and add an extra output node.  
Then create another subflow for the intent handling and connected that output to the endSession subflow.  
Node Red has some really powerful features, which might be more difficult to achieve in Home Assistant

### Source code
Below is the source code that you can import into Node Red
<pre>[{"id":"8591c4a62fd4fa69","type":"tab","label":"Voice Assistant","disabled":false,"info":"","env":[]},{"id":"1351d6d2fa70f73d","type":"subflow","name":"IntentRecognition","info":"","category":"","in":[],"out":[{"x":740,"y":80,"wires":[{"id":"4c98b5f7c024c1b7","port":0}]}],"env":[],"meta":{},"color":"#DDAA99"},{"id":"1b96cbfdd4f017ec","type":"subflow","name":"endSession","info":"","category":"","in":[{"x":60,"y":80,"wires":[{"id":"48633dbe0a8ae1a1"}]}],"out":[],"env":[],"meta":{},"color":"#DDAA99"},{"id":"bb91f986801e43ba","type":"subflow","name":"ChangeLightState","info":"","category":"","in":[{"x":80,"y":260,"wires":[{"id":"c5b9200b1009f25d"}]}],"out":[{"x":880,"y":260,"wires":[{"id":"cbb29b4ecb775077","port":0}]}],"env":[],"meta":{},"color":"#DDAA99"},{"id":"e1ba609b.982de","type":"server","name":"Home Assistant","version":2,"addon":true,"rejectUnauthorizedCerts":true,"ha_boolean":"y|yes|true|on|home|open","connectionDelay":true,"cacheJson":true,"heartbeat":false,"heartbeatInterval":"30"},{"id":"a13ca274a2daf558","type":"mqtt-broker","name":"HA","broker":"192.168.43.133","port":"1883","clientid":"","autoConnect":true,"usetls":false,"protocolVersion":"4","keepalive":"60","cleansession":true,"birthTopic":"","birthQos":"0","birthPayload":"","birthMsg":{},"closeTopic":"","closeQos":"0","closePayload":"","closeMsg":{},"willTopic":"","willQos":"0","willPayload":"","willMsg":{},"sessionExpiry":""},{"id":"9a813f7985a7524e","type":"mqtt in","z":"1351d6d2fa70f73d","name":"","topic":"hermes/intent/#","qos":"2","datatype":"json","broker":"a13ca274a2daf558","nl":false,"rap":true,"rh":0,"inputs":0,"x":190,"y":80,"wires":[["67e7d900b4334d8f"]]},{"id":"67e7d900b4334d8f","type":"change","z":"1351d6d2fa70f73d","name":"","rules":[{"t":"set","p":"sessionId","pt":"global","to":"payload.sessionId","tot":"msg"}],"action":"","property":"","from":"","to":"","reg":false,"x":400,"y":80,"wires":[["4c98b5f7c024c1b7"]]},{"id":"4c98b5f7c024c1b7","type":"switch","z":"1351d6d2fa70f73d","name":"FindIntent","property":"payload.intent.intentName","propertyType":"msg","rules":[{"t":"eq","v":"ChangeLightState","vt":"str"}],"checkall":"false","repair":false,"outputs":1,"x":600,"y":80,"wires":[[]]},{"id":"48633dbe0a8ae1a1","type":"template","z":"1b96cbfdd4f017ec","name":"End Session","field":"payload","fieldType":"msg","format":"handlebars","syntax":"mustache","template":"{\"sessionId\" : \"{{global.sessionId}}\", \"text\": \"{{payload}}\"}","output":"str","x":200,"y":80,"wires":[["b5265c4db72dc421"]]},{"id":"b5265c4db72dc421","type":"mqtt out","z":"1b96cbfdd4f017ec","name":"","topic":"hermes/dialogueManager/endSession","qos":"","retain":"","respTopic":"","contentType":"","userProps":"","correl":"","expiry":"","broker":"a13ca274a2daf558","x":450,"y":80,"wires":[]},{"id":"2a7aeea7519ba4b4","type":"api-call-service","z":"bb91f986801e43ba","name":"","server":"e1ba609b.982de","version":3,"debugenabled":false,"service_domain":"light","service":"turn_{{payload.state}}","entityId":"light.{{payload.entity}}","data":"","dataType":"jsonata","mergecontext":"","mustacheAltTags":false,"outputProperties":[],"queue":"none","x":550,"y":260,"wires":[["cbb29b4ecb775077"]]},{"id":"cbb29b4ecb775077","type":"template","z":"bb91f986801e43ba","name":"","field":"payload","fieldType":"msg","format":"handlebars","syntax":"mustache","template":"Ok, {{payload.name}} has been turned {{payload.state}}","output":"str","x":760,"y":260,"wires":[[]]},{"id":"c5b9200b1009f25d","type":"function","z":"bb91f986801e43ba","name":"GetName","func":"for (var i in msg.payload.slots) {\n    slot = msg.payload.slots[i]\n    if (slot.slotName == \"name\") {\n        msg.payload.name = slot.value.value\n        msg.payload.entity = slot.value.value.replace(\" \", \"_\")\n        break\n    }\n}\nreturn msg","outputs":1,"noerr":0,"initialize":"","finalize":"","libs":[],"x":200,"y":260,"wires":[["8994d934adb1afd3"]]},{"id":"8994d934adb1afd3","type":"function","z":"bb91f986801e43ba","name":"GetState","func":"for (var i in msg.payload.slots) {\n    slot = msg.payload.slots[i]\n    if (slot.slotName == \"state\") {\n        msg.payload.state = slot.value.value\n        break\n    }\n}\nreturn msg","outputs":1,"noerr":0,"initialize":"","finalize":"","libs":[],"x":340,"y":260,"wires":[["2a7aeea7519ba4b4"]]},{"id":"88168f2f16036aca","type":"subflow:1351d6d2fa70f73d","z":"8591c4a62fd4fa69","name":"","env":[],"x":240,"y":240,"wires":[["6b76fb0ef4800127"]]},{"id":"3bcc0fdf9a9af891","type":"subflow:1b96cbfdd4f017ec","z":"8591c4a62fd4fa69","name":"","env":[],"x":650,"y":240,"wires":[]},{"id":"6b76fb0ef4800127","type":"subflow:bb91f986801e43ba","z":"8591c4a62fd4fa69","name":"","env":[],"x":450,"y":240,"wires":[["3bcc0fdf9a9af891"]]}]
</pre>

