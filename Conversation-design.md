[go home](https://github.com/almarsk/convform/wiki/Home)

The approach to dialogue control taken in Convform is hybrid rule-based.

This means one has the option to make a fully rule-based chatbot with hardcoded answers and string-matching based intent recognition, fully rely on the openai API or look for something in the middle.\
\
The design is not done in a diagram interface. Instead we define [states](https://github.com/almarsk/convform/wiki/State) and [intents](https://github.com/almarsk/convform/wiki/Intent) and the connections between them.\
\
When Convform assembles the next reply, it takes into account all the [states](https://github.com/almarsk/convform/wiki/State) that have been matched and went through [rhematization](https://github.com/almarsk/convform/wiki/Rhematization).\
\
The way states can be matched is described in details in the [states section](https://github.com/almarsk/convform/wiki/State).