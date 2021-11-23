Rhasspy is able to publish Intents, similar to the Alexa and Dialogflow. 
More info about this can be found [here](https://www.home-assistant.io/integrations/intent_script/)

This can be set in the Intent Handling section. Choose "Send intents to Home Assistant".

There are some pro's and con's about intents. This biggest pro is probably that you can write intent scripts which can be used with the above mentioned voice assistants
A downside is whenever you want to add or change a behaviour, a restart of Home Assistant is needed.  
Debugging can also be hard.

### Add configuration
For using intents, there are two entries needed in the configuration.yaml of Home Assistant, so open the file and add

<pre>
intent:  
intent_script:
</pre>

The first is to let Home Asssistant know it can expect incoming intents and the latter is the part where the actual logic is being implemented

### End the session
As with the events, this page will also use the ChangeLightState as an example to create the logic needed.
The first we need to do is let Rhasspy know we are handling the intent. That is done by publishing a message with the sessionId to the hermes/dialogueManager/endSession topic.  
That way, Rhasspy know's the intent is handled and closes the session. Otherwise it will close the session with a timeout after about 30 seconds.

Just below the `intent_script:` add the line with the intentname you want to create code for. In this case `ChangeLightState`.  
Remember to indent it with 2 spaces after each colon, otherwise your configuration file will be invalid.  
Every property on the intent can be found by using the template {{_intent}}, sessionId is also a property.  

Add an action to publish a message, the configuration should now look like:  
![](https://github.com/rhasspy/rhasspy/blob/master/docs/img/wiki-intent-action.png)  
Again, pay attention to the indentation.

### Handle the intent slots
In the example, there are two lights: living room lamp and garage light. When spoken, the chosen light will be in the "name" slot and the action (turn on/off) is in the "state" slot.

Since having to create a script for every device is not very practical, the best way to handle this is by using templates. For a light, we only need the action and which entity id. As you can quickly spot, the devices have spaces in the name (garage light). Home Assistant does not have spaces in entity id's so there are two options:  

- change the names in your sentences
- replace the spaces in you automation with an underscore

Since we use the example as a base, a template is created to replace the space. The example assumes you have a light with an entity id garage_light. If you have a light with "Garage light" set as name, then the entity will be light.garage_light  

The slots on the intent are directly available in the script via templates. The slot for the state can be handled via {{state}}  
Add an action with

`- service_template: light.turn_{{state}}`

The data is also a template, we replace the space with an underscore to create light.garage_light:  
<pre>
data:
  entity_id: light.{{name.replace(' ','_')}}
</pre>
Note that there should be two spaces indentation before entity_id, making your total intent_script like this:  
![](https://github.com/rhasspy/rhasspy/blob/master/docs/img/wiki-intentscript-complete.png)

As you can see, we also change the "text" to make a more comprehensive response than just "ok"


### Expand the intent script
These are some basics about the intent_script, you can expand them to fit your needs in Home Automation

### Source code
If you want, you can copy the intent script from here and paste it in your configuration.yaml. Be sure to restart Home Assistant 
<pre>
intent:
intent_script:
  ChangeLightState:
    action:
      - service: mqtt.publish
        data:
          payload_template: '{"sessionId": "{{_intent.sessionId}}", "text" : "ok, {{name}} has been turned {{state}}"}'
          topic: hermes/dialogueManager/endSession
      - service_template: light.turn_{{state}}
        data:
          entity_id: light.{{name.replace(' ','_')}}
</pre>
