Rhasspy is able to publish Intents, similar to the Alexa and Dialogflow. 
More info about this can be found [here](https://www.home-assistant.io/integrations/intent_script/)

This can be set in the Intent Handling section. Choose "Send intents to Home Assistant".

There are some pro's and con's about intents. This biggest pro is probably that you can write intent scripts which can be used with the above mentioned voice assistants
A downside is whenever you want to add or change a behaviour, a restart of Home Assistant is needed.  
Debugging can also be hard.

### Add configuration
For using intents, there are two entries needed in the configuration.yaml of Home Assistant, so open the file and add

`intent:`  
`intent_script:`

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
The slots on the intent are directly available in the script via templates. The slot for the state can be handled via {{state}}  
Add an action with

`- service_template: light.turn_{{state}}`

The data is also a template, add this as well  
``        data:``  
          ``entity_id: light.{{name.replace(' ','_')}}``

