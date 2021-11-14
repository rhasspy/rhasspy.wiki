# Installation of Rhasspy as Addon (Raspberry Pi)

The page assumes you have installed Home Assistant on a Raspberry Pi using this tutorial
https://www.home-assistant.io/installation/raspberrypi

## Add the Rhasspy Hassio Add-on repository
Browse to the Supervisor tabs on the left menu in Home Assistant and click on the Add-on store tabs.
![](https://github.com/rhasspy/rhasspy/blob/master/docs/img/wiki-addonstore.png)
On that page, click on the three vertical dots on the right and add this repo: https://github.com/rhasspy/hassio-addons
![](https://github.com/rhasspy/rhasspy/blob/master/docs/img/wiki-add-repo.png)

After that, scroll down on the Add-on store, where you will find all add-on available from that repo. There are add-on for TTS, but on this tutorial choose Rhasspy Assistant
![](https://github.com/rhasspy/rhasspy/blob/master/docs/img/wiki-added-repo.png)

Click install.

For connection with Home Assistant, it is important that both Rhasspy and Home Assistant are on the same MQTT broker.
If you do not already have a broker somewhere, it is recommended to use the MQTT Add-on in Home Assistant.
You can find a guide here: https://github.com/home-assistant/addons/blob/master/mosquitto/DOCS.md
Create a user for Rhasspy or whatever fits your needs, that user is being used by Rhasspy later on.

Assuming you have a broker setup, start the Rhasspy Add-on. After starting, the Rhasspy frontend should be available on your Home Assistant device with port 12101. Browse to that page for further configuration.

## General configuration
You can read about configuration of the microphone in the next section, but there are a lot of general setting which apply to both methods.
This guide is here to set those options and connect Rhasspy to Home Assistant via MQTT

## Rhasspy as a single instance with microphone
If you have Home Assistant and Rhasspy running on a device with a microphone, you can follow [this guide](https://github.com/rhasspy/rhasspy/wiki/Rhasspy-and-Home-Assistant-on-a-device-with-a-microphone)
There are a lot of options, but that guide is written for a Raspberry Pi with an USB microphone

## Rhasspy as a base on a device without microphone.
If you have Home Assistant, there is a good change it is running on a device somewhere in a closet.
In that case, it is very likely there is no microphone attached. You can follow this guide to use Rhasspy as a base/server and learn how to add various satellites

