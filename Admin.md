An admin interface is found at /admin.\
The login script in *routes/admin/login.py* currently lets everything through.

In the admin, there are __folders__ and __flows__.

### Folders 
- can be created on the last line
- can be archived by the floppy disk button
- currently can't be renamed

#### Top archive button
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

### Reader


### Editor


### Tester


### Make a chatbot


### Run a chatbot
