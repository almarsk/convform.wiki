### CStatus
Conversation status (CStatus for short) represents the current belief state of the chatbot.\
It is passed to convform along with a [flow](https://github.com/almarsk/convform/wiki/Conversation-design#Flow) and user answer to produce the next CStatus.\
It includes the next chat bot answer.

A CStatus consists of
- __number of bot turns__ 
    - Keeps track of how many turns the chatbot had
    - Is not taken into account in producing the next CStatus other than incrementing it's value
    - Each CStatus is logged during the conversation, so it can be handy while debugging
- __previous last states__ 
    - are copied over from the previous CStatus 
    - to determine the next possible intents
- __possible intents__
    - intents of *previous last states*
    - *context intents* of previous CStatus
- __prompt log__ 
    - serves only for debugging
    - shows all the prompts and their outcomes used in producing current CStatus
- __matched intents__ more about intent matching in [intent matching](https://github.com/almarsk/convform/wiki/CStatus#Intent-matching)
- __last states__ *matched states* + *context states* of previous CStatus [rhematized](https://github.com/almarsk/convform/wiki/CStatus#Rhematization
- __number of turns since initiative__ 
    - plays a role in [rhematization](https://github.com/almarsk/convform/wiki/CStatus#Rhematization
    - if there is a state of *type Initiative* in *last states*, this value will be 0
    - otherwise the value is incremented
- __initiativity__ 
    - plays a role in [rhematization](https://github.com/almarsk/convform/wiki/CStatus#Rhematization
    - if any of the last states have initiativity set, the CStatus value is set to the smallest of them
    - otherwise it stays at its current value
    - default is 1
- __context intents__
    - taken from *last states* and *matched intents*
    - used in possible intents for the next CStatus
- __context intents__
    - taken from *last states*
    - no taken from intents, because that is already the *adjacent states*
    - added to rhematization in the next CStatus
- __history intents__ 
    - a list of lists of matched intents
    - just for debugging
- __history states__ 
    - a list of lists of *last states*
    - just for debugging
- __states usage__
    - map of states and how many times they've been used
    - plays a role in [rhematization](https://github.com/almarsk/convform/wiki/CStatus#Rhematization)
    - interacts with the iteration of states
    - used to filter out overiterated states
- __coda__
    - bool
    - determines whether the conversation is in its closing phase
    - if any [state](https://github.com/almarsk/convform/wiki/Conversation-design#State) in *last states* is in *coda* in [flow](https://github.com/almarsk/convform/wiki/Conversation-design#Flow), coda is set to true
    - plays a role in [rhematization](https://github.com/almarsk/convform/wiki/CStatus#Rhematization)
- __raw say__ a list of *say* components with info about whether they are a prompt or not
- __prompted say__ same as *raw say* but [prompts are resolved](https://github.com/almarsk/convform/wiki/CStatus#Prompt-resolution)
- __say__
    - final next bot answer
    - the function just joins the *prompted say* list as of now, but this is the place for final processing
- __end__
    - bool
    - if there is no content in the *say attributes*, it is set to true
    - used in frontend to spin up the questionnare at the end
- __turns history__
    - keeps track of the conversation
    - can be used for debugging
    - mainly used for resolving *prompt says* which require context

### Intent matching

### Rhematization

### Prompt resolution
