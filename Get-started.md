### Make a chatbot
- in admin home page write a name and hit enter
- new flow appears, but it is not valid so far
- click the tool button to open the editor
- at least one state needs to exist but recommended is two - intro and outro (names are arbitrary)
- create them in the center panel
- To make the chatbot say things
    - open each state 
    - fill in something for the chatbot to say 
    - click the enter button
    - save using the save button.
- click on the globe button and fill in the intro state in *track* and outro state in *coda*
- flow is now valid, but not interactive
- to see how branching and prompting works, check [Conversation design](https://github.com/almarsk/convform/wiki/Conversation-design)

** Note: TODO Built-in example flows

### Run a chatbot
- To run a flow click the __rocket button__
- To share the flow with someone else, copy its link by the __staple button__
    - the app needs to be [deployed](https://flask.palletsprojects.com/en/3.0.x/deploying/) for that