Rhasspy is able to fire event on Home Assistant. This can be done in the Intent Handling section.
Choose "Send events to Home Assistant".

There are some pro's and con's about sending events. 
This biggest pro is probably that when using events, you can create Automations from within Home Assistant with platform "event" as a trigger.
So when you create a new intent or if you want to change to logic in your intent handling, you can simply add or change an automation and reload it.
There is no need to restart Home Assistant that way. Debugging is easy with the event listener page and the automation traces.  
A downside is that other (voice assistants) systems also need to trigger those events if you want to reuse them.

The page uses the ChangeLightState intent as an example, when you do a clean install of Rhasspy this intent is listed in the sentences.

In Home Assistant, go to **Configuration->Automations** and click on the "Add automation" on the bottom of the page.
![](https://github.com/rhasspy/rhasspy/blob/master/docs/img/wiki-add-automation.PNG)

Then click "start with an empty automation"
Give is it a name (ChangeLightState) and scroll to Triggers
Choose "Event" as trigger type and set the Event type input box to "rhasspy_ChangeLightState"
![](https://github.com/rhasspy/rhasspy/blob/master/docs/img/wiki-eventtype.PNG)


This example will not use any conditions, but if it is needed in your use-case you can add them.
Scroll down to "Actions"

### End the session
The first thing what needs to do be done is let Rhasspy know we did something. To do that, a message is published to the hermes/dialogueManager/endSession topic with the sessionId and an optional text message. That text message will be translated to an audio response in the TTS system of Rhasspy

Add an action with Action Type "Call service" and as the service "MQTT: Publish".
Set the Topic to "hermes/dialogueManager/endSession" and tick the box in front of "Payload Template"

To let Rhasspy know which session is ended, the sessionId from the trigger is used.
This can be found by the trigger.event.data._intent.sessionId, note the underscore before intent.
A as simple response, a "Ok" is send back

The payload needs to be a json, fill in `'{"sessionId": "{{trigger.event.data._intent.sessionId}}", "text" : "ok" }'`
The ok will be a TTS response on the speaker.

Click save to save to automation, then action box will probably show a warning like "Visual editor is not supported for this configuration"
This is ok, because we are using templates (the {{trigger.}} stuff) and that is not supported by the Visual editor
![](https://github.com/rhasspy/rhasspy/blob/master/docs/img/wiki-automation-action.PNG)

When this is done, whenever "turn on the garage light" is spoken, the rhasspy_ChangeLightState is triggered and "ok" will be the answer from Rhasspy.
Now the automation actually needs to do something.

### Handle the intent slots
In the example, there are two lights: living room lamp and garage light.
When spoken, the chosen light will be in the "name" slot and the action (turn on/off) is in the "state" slot.

If you want to check on what is called, go to the Developer Tools in Home Assistant and select the "Events" tabs.
Enter "rhasspy_ChangeLightState" in the Listen to events box and click "start listening". Now the event is shown whenever it is triggered.
The might be helpful to see what needs to be used in the automation, the whole intent data is available via trigger.event.data._intent as an object.

Since having to create an automation for every device is not very practical, the best way to handle action is by using templates.
For a light, we only need the action and which entity id.
As you can quickly spot, the devices have spaces in the name (garage light). Home Assistant does not have spaces in entity id's so there are two options  
- change the names in your sentences
- replace the spaces in you automation with an underscore

Since we use the example as a base, a template is created to replace the space. 
The example assumes you have a light with an entity id garage_light. If you have a light with "Garage light" set as name, then the entity_id will be light.garage_light  

Go back to the automation you have created for ChangeLightState and scroll down to "Actions" again.
Click on "Add action".  
Since we need to add template and the visual editor does not support that, click on the three vertical dots on the right and choose "Edit in YAML"
![](https://github.com/rhasspy/rhasspy/blob/master/docs/img/wiki-add-action-yaml.png)
A call has to be made to a service for turning a light on or off, this is done via `light.turn_off` and `light.turn_on`. 
But this automation must be able to do both, so we use a template. 

The slots are available on the event via trigger.event.data.\<slotname>, so the state will be trigger.event.data.state. 
Add this line to the automation field

`service_template: light.turn_{{trigger.event.data.state}}`

Also, we want the name of the light. We need to pass the entity as data to the service:  

`data:  `
  `entity_id: light.{{trigger.event.data.name}}`

The entity_id must have an indent of two spaces!
The action should look like this:
![](https://github.com/rhasspy/rhasspy/blob/master/docs/img/wiki-add-action-light.png)


When going back to the Developer Tool and listening to the event, the problem with the spaces in the name can be quickly spotted:  
![](https://github.com/rhasspy/rhasspy/blob/master/docs/img/wiki-incorrect-servicecall.png)

The service will be called with an enity_id of "garage light", which is not supported so we need to change the template to replace the space with an underscore.  

Change the enity_id template like this: `entity_id: light.{{trigger.event.data.name.replace(' ', '_')}}`  
So when the service is called, the enitiy_id will look like this:
![](https://github.com/rhasspy/rhasspy/blob/master/docs/img/wiki-correct-servicecall.PNG)

### Change TTS response
At this point, Rhasspy will always respond with "ok". If you want to let Rhasspy also to speak what is done and where, you can expand the "text" node in the MQTT.publish call, also with a template:

`'{"sessionId": "{{trigger.event.data._intent.sessionId}}", "text" : "ok, {{trigger.event.data.name}} has been turned {{trigger.event.data.state}}." }'`


### Expand your automation
After implementing this starter, you can further expand your automations.  
Using templates is a powerful way to group your automations.
Check the documentation on templates [here](https://www.home-assistant.io/docs/configuration/templating/)

### Source code
You can copy the source code from below and copy it in the automation.yaml. Be sure to restart Home Assistant or reload the automations.
<pre>
- id: '1637272412410'
  alias: ChangeLightState
  description: ''
  trigger:
  - platform: event
    event_type: rhasspy_ChangeLightState
  condition: []
  action:
  - service: mqtt.publish
    data:
      topic: hermes/dialogueManager/endSession
      payload_template: '{"sessionId": "{{trigger.event.data._intent.sessionId}}",
        "text" : "ok"}'
  - service_template: light.turn_{{trigger.event.data.state}}
    data:
      entity_id: light.{{trigger.event.data.name.replace(' ', '_')}}
  mode: single
</pre>


