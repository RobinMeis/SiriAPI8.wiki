This page describes each feature of SiriAPI8.
## Example
This example will respond to hello followed by any word with "You said hello to any word"

```python
from SiriAPI8.SiriAPI import *

def hello(q, wildcards): #Answer function
    print ("You said Hello to " + wildcards[0])

SiriAPI = SiriAPI("icloud_mail@me.com", "Password") #Create SiriAPI8 object
SiriAPI.action.add([['hello', '*'], hello) #Add answer function for hello *
SiriAPI.connect() #Connect to iCloud

input("Press any key...\n")
SiriAPI.disconnect() #Close connection

```
## Basic Functions

**SiriAPI**(email, password)

Creates a new object of SiriAPI8. Requires your iCloud Mail and password
***

SiriAPI.**connect**()

Connects to iCloud with the specified email and password
***

SiriAPI.**disconnect**()

Closes connection to iCloud
***
SiriAPI.**action.add**(find, call)

Creates a new action based on the search criteria _find_ for which will run function _call_ if the spoken text matches. Read more about Search Criteria & Wildcards

Returns the ID of the action **(int)**
***

SiriAPI.**action.modify**(id, find, call)

Modifies _find_ and _call_ of the action with the ID _id_. If _find_ or _call_ are set as -1 the old value will be kept. Changing _call_ of _id_ 0, you can set your own not found function. Changing _find_ does not affect the not found function.
Returns **(boolean)**, True if _id_ was found, otherwise False
***

SiriAPI.**action.remove**(id)

Remove action with the ID _id_
Returns **(boolean)**, **True** if _id_ was found, otherwise **False**. The error action _id_ 0 can't be deleted. It will return **False**.
***

SiriAPI.**action.list**()

Lists all actions in a list
***

## Advanced Functions

SiriAPI.**get_version**()

Returns the version of SiriAPI8 in a string
***