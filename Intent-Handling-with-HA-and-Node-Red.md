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

### Add subflow for Intent Recognition

- todo

### End the session sublow

- todo

### Add subflow for ChangeLightState
- todo