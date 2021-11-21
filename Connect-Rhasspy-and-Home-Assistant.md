For connection with Home Assistant, it is recommended that both Rhasspy and Home Assistant are on the same MQTT broker. This is because when Home Assistant handles the intent, it can post a message to Rhasspy for ending the session. It is also possible to send a speech response back to Rhasspy that way. This will be explained later.

If you do not already have a broker somewhere, it is recommended to use the MQTT Add-on in Home Assistant.
You can find a guide here: https://github.com/home-assistant/addons/blob/master/mosquitto/DOCS.md
Create a user for Rhasspy or whatever fits your needs, that user is being used by Rhasspy later on.

Go to the webUI of Rhasspy on port 12101 and click on the first icon, it will be labeled External MQTT or Internal MQTT.
Set it to External and put the hostname or ip address in the host input box. 1883 is the default port, which should be ok.  
Fill in the username and password you have created in the previous section earlier.
You can also change the siteId to base, server or whatever you want. Default is also ok, but if you want to add satellites later it is best to choose a good name.
![](https://github.com/rhasspy/rhasspy/blob/master/docs/img/wiki-mqtt-settings.png)

Set the Intent Handling to Home Assistant. You can choose the send intents or events, it does not matter at this point because the next pages will provide examples for both settings. And also with Node-Red, in which case it does not even matter what the setting is.

Since you have installed Rhasspy as Add-on, it should not be needed to supply a url and token. But you can provide it if some things do not work.
![](https://github.com/rhasspy/rhasspy/blob/master/docs/img/wiki-intenthandling.png)

**Continue with Intent Handling via:**  
- [Events](https://github.com/rhasspy/rhasspy/wiki/Intent-Handling-with-HA-and-Events)  
- [Intents](https://github.com/rhasspy/rhasspy/wiki/Intent-Handling-with-HA-and-Intents) 
- [Node Red](https://github.com/rhasspy/rhasspy/wiki/Intent-Handling-with-HA-and-Node-Red)  
