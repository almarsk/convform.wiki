**Note: this wiki is currently in the works, there will be missing information. Feel free to reach out**

### Introduction 
Welcome to the Convform wiki!\
\
At its core, convform is a program, that accepts
- a CStatus (conversation status)
- user utterance
- a Flow definiton,

and returns the next CStatus.

Other than that there is a webapp including
- a runtime environment where users 
    - are able to have a conversation with the chatbot
    - are shown the resulting utterance (say) of the chatbot and 
    - can input the following answer
- an admin allowing to create, edit, test, maintain and run different flows and distribute links for running

### Contents
   [Conversation design](https://github.com/almarsk/convform/wiki/Conversation-design) - what is convform about\
    - [Convcore](https://github.com/almarsk/convform/wiki//Conversation-design#Convcore) - dialogue control engine\
    - [State](https://github.com/almarsk/convform/wiki/Conversation-design#State) - a class representing a chatbot self-expression unit\
    - [Intent](https://github.com/almarsk/convform/wiki/Conversation-design#Intent) - a class representing a chatbot understanding unit\
    - [Flow](https://github.com/almarsk/convform/wiki/Conversation-design#Flow) - a class representing one chatbot / flow / script / dialogue tree\
   [CStatus](https://github.com/almarsk/convform/wiki/CStatus) - a class representing the chatbot belief state
- [intent matching](https://github.com/almarsk/convform/wiki/CStatus#Intent-matching) - how matched intents are determined
- [rhematization](https://github.com/almarsk/convform/wiki/CStatus#Rhematization) - processing adjacent and context states to produce sensible last states
- [prompt resolution](https://github.com/almarsk/convform/wiki/CStatus#Prompt-resolution) - how prompt *says* are resolved into actual utterance text


[Admin](https://github.com/almarsk/convform/wiki/Admin) - an overview of admin user interface\
 - [Editor](https://github.com/almarsk/convform/wiki/Admin#Editor) - an overview of the flow editor\
 - [Reader](https://github.com/almarsk/convform/wiki/Admin#Reader) - how to read conversations that have happened\
 - [Tester](https://github.com/almarsk/convform/wiki/Admin#Tester) - how to test and tweak CStatus\
\
 - [Make a chatbot](https://github.com/almarsk/convform/wiki/Admin#Make-a-chatbot) - the minimum steps to make a chatbot work\
 - [Run a chatbot](https://github.com/almarsk/convform/wiki/Admin#Run-a-chatbot) - talk to a chatbot or have someone else talk to it
   
