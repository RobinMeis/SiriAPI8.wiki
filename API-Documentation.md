This page describes each feature of SiriAPI8.
## Example
This example will respond to hello followed by any word with You said hello to any word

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
In the following section, the basic functions from the example are explained

**SiriAPI**(email, password)
Creates a new object of SiriAPI8. Requires your iCloud Mail and password
***


