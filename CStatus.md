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

### Intent matching

### Rhematization

### Prompt resolution
