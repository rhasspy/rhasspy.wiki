When you browse to port 12101 on you Home Assistant/Rhasspy device, you will see something like this page:

The button are all black, because you did not yet set any option, we will do so now

### Connect Rhasspy to the same broker as Home Assistant
By default, Rhasspy uses it's own MQTT broker, which can be very useful but we want to connect it to the same broker as Home Assistant.
Choose the button for MQTT and select "external". Set the host to you Home Assistant hostname or IP address, you can leave the port to 1883
Fill in the username and password you created in Home Assistant.
Click save or continue to the options below.

### Enable Wake Word
Navigate to the Wake Word section and select Porcupine (Recommended). There are various options here, but you can experiment by yourself with that. After selecting, click "Save and Restart required", click OK on the pop-up to restart Rhasspy.

After restarting, click on the refresh button and choose "porcupine_raspberry-pi.ppn". Save the settings again.