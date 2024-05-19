todo: add intent iteration\
todo: add context intents in state

The approach to dialogue control taken in Convform is hybrid rule-based. This means one has the option to make a fully __rule-based__ chatbot with __hardcoded answers__ and __string-matching based intent recognition__, fully rely on the openai API to __resolve prompts__ or look for something in the middle.\
\
The design is __not__ done in a __diagram__ interface. Instead we define [__states__](https://github.com/almarsk/convform/wiki/State) and [__intents__](https://github.com/almarsk/convform/wiki/Intent) and the connections between them.\
\
When Convform assembles the next reply, it takes into account __all the [states](https://github.com/almarsk/convform/wiki/State)__ that have been matched and went through [rhematization](https://github.com/almarsk/convform/wiki/Rhematization). This means, it is not a traditional state machine in the sense that from each state only one direction can be taken. Implications of this are discussed [here](https://github.com/almarsk/convform/wiki/CStatus#Rhematization). \
\
The way states can be matched and considered for the next [CStatus](https://github.com/almarsk/convform/wiki/CStatus) is described in details in the [here](https://github.com/almarsk/convform/wiki/CStatus#Intent-matching).

### Convcore

The convcore directory is where the python facilitating the main functionality of convform lives.\
Key classes are [__Flow__](https://github.com/almarsk/convform/wiki/Conversation-design#Flow), [__Intent__](https://github.com/almarsk/convform/wiki/Conversation-design#Intent), [__State__](https://github.com/almarsk/convform/wiki/Conversation-design#State) and [__ConversationStatus__](https://github.com/almarsk/convform/wiki/CStatus).

### Flow
A flow describes one chatbot or one piece of conversation design.\
\
A flow consists of 
- __a list of states__ 
- __a list of intents__,
- __the track__ a list of backbone states of the conversation
    - pointing at the entry point of the conversation and
    - determining the next state in case 
        - there is no state selected and
        - turns since initiative value >= initiativity
- __a coda__ a list similar to *the track*, except 
    - it is being used once all the track states are overiterated and 
    - when theres no other states to pick, it end the conversation
- __persona__ text that is being used at the start of all the *say* prompts
- __instructions__ text displayed to the user before a chat starts

### Intent
An Intent represents user behavior, dialogue act or literal content of user answer.\
\
An intent consists of
- __a name__
- __a match against__ a list of clues to determine, whether the intent is matched, if it is found in *possible intents*
    - strings to *string-match* using regex
    - prompt that describe the *user behavior*
        - different chaining the prompts can be used, the default chain is called basic
            - to create new chain, 
                - its script should be added in convcore/prompting/chains/state 
                - and its name added in the registered_chains.py file
- __adjacent__ states that are considered in [rhematization](https://github.com/almarsk/convform/wiki/Rhematization) if intent is matched
- __context intents__ intents that are always considered *possible intents* until matched or end of conversation if intent is matched. Can be useful if we expect some user behavior based on previous *user behavior*.
- __iterate states__ states whos usage in usage history is incremented if intent is matched. Useful if a *say* in a state becomes obsolete based on some *user behavior*.

### State
A state represents one component of a bot utterance and all the relevant information.\
\
A state consists of
- __a name__
- __intents__ a map of intents 
    - If previous CStatus has a state in its *last states*, its intents will be considered *possible intents*. 
    - Intent names are keys here
    - values are states, that are added to adjacent of respective intents and considered in [rhematization](https://github.com/almarsk/convform/wiki/Rhematization) if their parent intent is matched.
- __say__ a list of possible chatbot *say* components.
    - prompt
        - with a couple of previous turns for context by default
        - without context if state is emphasized and comes out as last of emphasized states in rhematization
        - different chaining the prompts can be used, the default chain is called basic
            - to create new chain, 
                - its script should be added in convcore/prompting/chains/state 
                - and its name added in the registered_chains.py file
    - string that is just returned
- __response_type__ 
    - Responsive, Inititative, Connective or Flexible
    - Plays a role in [rhematization](https://github.com/almarsk/convform/wiki/Rhematization).
- __emphasis__ 
    - bool value
    - If any of selected state are emphasised, only emphasised states are taken into account and only one is chosen for final *say*.
- __iteration__
    - How many times a state can be used in a conversation.
    - If its usage in *states usage history* is higher than this value, it is dissmissed even if considered (adjacent or context).
- __initiativity__
    - Can change the [CStatus](https://github.com/almarsk/convform/wiki/CStatus) value of initiativity.
- __context states__ gives a state to consideration without matching
- __context intents__ same as in intents
- __iterate states__ same as intents
