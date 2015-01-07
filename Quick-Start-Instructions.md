These instructions require, that you already installed SiriAPI8 as described [here](https://github.com/HcDevel/SiriAPI8/wiki/Installation).

1. First of all, make sure that iCloud sync of your Notes is enabled. Goto Settings => iCloud and check if Note sync is enabled. Otherwise enable it.
2. Open the example.py for editing. You will find a copy in the extracted / cloned directory
3. Change your Email address to your iCloud Mail address and the password
4. Now you can run example.py as described in the installation instructions
5. Open Siri and say ```create note iphone hello anybody```. Also try to say other names than anybody
6. You notice will that SiriAPI8 returns "You said Hello to <name>". If you say something different, the default function will return an error because the command wasn't recognized but now you can start and create one. You find more instructions in the [API Documentatation](https://github.com/HcDevel/SiriAPI8/wiki/API-Documentation).