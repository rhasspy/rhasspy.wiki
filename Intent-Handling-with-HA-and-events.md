Rhasspy is able to fire event on Home Assistant. This can be done in the Intent Handling section.
Choose "Send events to Home Assistant".

There are some pro's and con's about sending events. 
This biggest pro is probably that when using events, you can create Automations from within Home Assistant with platform "event" as a trigger.
So when you create a new intent or if you want to change to logic in your intent handling, you can simply add or change an automation and reload it.
There is no need to restart Home Assistant that way.
A downside is that other (voice assistants) systems also need to trigger those events if you want to reuse them.

The page uses the ChangeLightState intent as an example, when you do a clean install of Rhasspy this intent is listed in the sentences.

In Home Assistant, go to **Configuration->Automations** and click on the "Add automation" on the bottom of the page. Then click "start with an empty automation"
Give is it a name (ChangeLightState) and scroll to Triggers
Choose "Event" as trigger type and set the Event type input box to "rhasspy_ChangeLightState"