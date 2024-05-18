todo: add intent iteration
todo: add prompting chains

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
- __last states__ *matched states* + *context states* of previous CStatus [rhematized](https://github.com/almarsk/convform/wiki/CStatus#Rhematization)
- __number of turns since initiative__ 
    - plays a role in [rhematization](https://github.com/almarsk/convform/wiki/CStatus#Rhematization)
    - if there is a state of *type Initiative* in *last states*, this value will be 0
    - otherwise the value is incremented
- __initiativity__ 
    - plays a role in [rhematization](https://github.com/almarsk/convform/wiki/CStatus#Rhematization)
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
- __raw say__ 
    - a list of *say* components with info about whether they are a prompt or not
    - random *say* is chosen from each *last state*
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
- Intent matching here is relatively straight forward. 
- Each intent has a list of clues which are either a __regex__ or a __prompt__. 
- If any of the regexes is matched, the intent is matched.
- The index of the starting character is kept for [__rhematization__](https://github.com/almarsk/convform/wiki/CStatus#Rhematization). 
- All the prompts are put in one prompt as a [__function call__](https://platform.openai.com/docs/guides/function-calling). 
- The prompt is asking to return the starting indexes of where the different intent descriptions start in the user input.
- -1 if they are not there. 
- The indexes returned usually aren't exact, but the the __order of appearance__ usually corresponds.
- Using more than __one prompt per intent__ is perhaps __ineffiecient__. 
- Prompt based intent matching is the __most important__ but also the __least reliable__ part of convform. 
- Each prompt requires quite a bit of __trial and error__ to work.

__Note: TODO flexible implementation of [Langchain](https://python.langchain.com/docs/expression_language/primitives/sequence/) to allow for various LLM chains and LLM providers__

__Note: Prompting has some hardcoded Czech in it for now, edit in__
- __convcore/prompting/intent_reco.py__
- __convcore/prompting/resolve_prompt.py__

### Prompt resolution
- Prompt resolution for *says* is relatively simple.
- All the *prompt says* are resolved concurrently by an API call.
- The prompt consists of *persona*, a couple previous turns and the prompt.
- *emphasized* state don't use the context in the prompt.

### Rhematization
Rhematization is the process of ordering the [states](https://github.com/almarsk/convform/wiki/Conversation-design#State) which has direct impact on how components of the final answer will be ordered. In convform following steps are taken
- *adjacent states* of *matched intents* are ordered by the index of their match. 
    - This index is acquired either 
        - from the regex 
        - or, less reliably, from an LLM.
- *context states* are appended at the end.
    - It is up to debate whether that's the correct approach.
    - Maybe the start would be better.
    - Maybe it should be configurable.
    - Context states should be used relatively sparingly though, so this shouldn't be a huge problem.
- filter out overiterated states
    - check each states iteration value and it's usage value is *states usage*
    - rule out states which have a __smaller or equal__ __iteration__ than __usage__ 
    - states of *type Connective* are only ruled out if they are followed by a *type Flexible* or a *type Initiative* state that is getting ruled out
- All the *type Initiative* states and their previous *type Connective* state (if there is one) are taken out and only the last is appended at the end.
    - The idea is to respond all the the things we match but not overload the user with multiple questions.
- If there are *emphasised states* return only the last emphasised state
- If there are no *initiative states*, it is *not coda* and *turns since initiative* are higher or equal to *initiativity*, the next least *iterated state* from *the track* is appended.
- If there are no *rhematized states*, next least iterated coda state is added, if there is a nonoveriterated one, which results in coda starting.
- Conversation can go for however long until coda states run out.
- Otherwise no states are added which ultimately results in end of conversation.





