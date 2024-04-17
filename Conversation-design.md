[go home](https://github.com/almarsk/convform/wiki/)

The approach to dialogue control taken in Convform is hybrid rule-based. This means one has the option to make a fully __rule-based__ chatbot with __hardcoded answers__ and __string-matching based intent recognition__, fully rely on the openai API to __resolve prompts__ or look for something in the middle.\
\
The design is __not__ done in a __diagram__ interface. Instead we define [__states__](https://github.com/almarsk/convform/wiki/State) and [__intents__](https://github.com/almarsk/convform/wiki/Intent) and the connections between them.\
\
When Convform assembles the next reply, it takes into account __all the [states](https://github.com/almarsk/convform/wiki/State)__ that have been matched and went through [rhematization](https://github.com/almarsk/convform/wiki/Rhematization). This means, it is not a traditional state machine in the sense that from each state only one direction can be taken. Implications of this are discussed [here](https://github.com/almarsk/convform/wiki/Rhematization). \
\
The way states can be matched and considered for the next [CStatus](https://github.com/almarsk/convform/wiki/CStatus) is described in details in the [here](https://github.com/almarsk/convform/wiki/State).

### Convcore

The convcore directory is where the python facilitating the main functionality of convform lives.\
Key classes are [__Flow__](https://github.com/almarsk/convform/wiki/Conversation-design#Flow), [__Intent__](https://github.com/almarsk/convform/wiki/Conversation-design#Intent), [__State__](https://github.com/almarsk/convform/wiki/Conversation-design#State) and [__ConversationStatus__](https://github.com/almarsk/convform/wiki/CStatus).

### Flow
Flow consists of 
- __a list of states__, 
- __a list of intents__, 
- __the track__ - a list of backbone states of the conversation
    - pointing at the entry point of the conversation and
    - determining the next state in case 
        - there is no state selected and
        - turns since initiative value >= initiativity
- __a coda__ - a list similar to *the track*, except 
    - it is being used once all the track states are overiterated and 
    - when theres no other states to pick, it end the conversation
- __persona__ - text that is being used at the start of all the *say* prompts
- __instructions__ - text displayed to the user before a chat starts

### State


### Intent


### Conversation Status
Pulls it all together and therefore has a [page of its own](https://github.com/almarsk/convform/wiki/CStatus)
