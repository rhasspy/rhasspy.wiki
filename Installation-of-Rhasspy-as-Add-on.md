# Installation of Rhasspy as Addon (Raspberry Pi)

The page assumes you have installed Home Assistant on a Raspberry Pi using this tutorial
https://www.home-assistant.io/installation/raspberrypi

### Add the Rhasspy Hassio Add-on repository
Browse to the Supervisor tabs on the left menu in Home Assistant and click on the Add-on store tabs.
![](https://github.com/rhasspy/rhasspy/blob/master/docs/img/wiki-addonstore.png)
On that page, click on the three vertical dots on the right and add this repo: https://github.com/rhasspy/hassio-addons
![](https://github.com/rhasspy/rhasspy/blob/master/docs/img/wiki-add-repo.png)

After that, scroll down on the Add-on store, where you will find all add-on available from that repo. There are add-on for TTS, but on this tutorial choose Rhasspy Assistant
![](https://github.com/rhasspy/rhasspy/blob/master/docs/img/wiki-added-repo.png)

Click install and start the Rhasspy Add-on. After starting, the Rhasspy frontend should be available on your Home Assistant device with port 12101. Browse to that page for further configuration following the [Getting started](https://rhasspy.readthedocs.io/en/latest/tutorials/#getting-started-guide) guide

### Connect Rhasspy to Home Assistant
When everything for Rhasspy is setup, both Rhasspy and Home Assistant must be connected to the same MQTT broker.
[This page](https://github.com/rhasspy/rhasspy/wiki/Connect-Rhasspy-and-Home-Assistant) shows how this can be accomplished