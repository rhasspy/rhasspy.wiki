For connection with Home Assistant, it is recommended that both Rhasspy and Home Assistant are on the same MQTT broker. This is because when Home Assistant handles the intent, it can post a message to Rhasspy for ending the session. It is also possible to send a speech response back to Rhasspy that way. This will be explained later.

If you do not already have a broker somewhere, it is recommended to use the MQTT Add-on in Home Assistant.
You can find a guide here: https://github.com/home-assistant/addons/blob/master/mosquitto/DOCS.md
Create a user for Rhasspy or whatever fits your needs, that user is being used by Rhasspy later on.

