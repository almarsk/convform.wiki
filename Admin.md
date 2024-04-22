An admin interface is found at /admin.\
The login script in *routes/admin/login.py* currently lets everything through.

In the admin, there are __folders__ and __flows__.

### Folders 
- can be created on the last line
- can be archived by the floppy disk button
- currently can't be 
__Top archive button__
The top folder button helps 
- view all archived folders
- view the *archived* flows folder
- display the stash button that removed all archived flows and folders

### Flows
- can be created on the last line
- are created in the currently active folder
- if active folder is *all*, they are created in *workspace* folder
- a flow can be __dragged by its label__ to another folder

#### flow controls
from left:
- __rocket__ runs a flow. Only displays if flow is valid
- __staple__ copies url of flow in clipboard
- __pencil__ renames flow
- __book__ opens [Reader](https://github.com/almarsk/convform/wiki/Admin#Reader)
- __crane or tool__ opens [Editor](https://github.com/almarsk/convform/wiki/Admin#Editor)
    - displays *crane* if flow is valid
    - displays *tool* if its invalid
- __twins__ duplicates flow
- __download__ exports flow in json, see more at [Flow](https://github.com/almarsk/convform/wiki/Admin#Flow)
- __floppy disk__ archives flow

### Editor


### Reader
The reader interface allows to read through the conversations.\
There is a __home button__, an __export all conversations button__ and __all conversations listed__ with basic meta data\
\
When clicked, a conversation record displays a navbar, meta data of the conversation and its transcript.\
Each bot turn has two buttons
- __microscope__ shows the [CStatus](https://github.com/almarsk/convform/wiki/CStatus) of given turn.
- __rocket__ 
    - only displays if flow is valid
    - goes into [Tester](https://github.com/almarsk/convform/wiki/Admin#Tester)
    - here [CStatus](https://github.com/almarsk/convform/wiki/CStatus) can be debugged.

### Tester
- in the center
    - form with relevant fields of [CStatus](https://github.com/almarsk/convform/wiki/CStatus)
    - button to run it
- on the left 
    - all the states and intents that are available in the flow
    - if there are any invalid states or intents in the CStatus form, they will be mentioned here.
- on the right
    - the next CStatus will be displayed once the run button is clicked

