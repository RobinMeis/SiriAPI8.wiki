# THIS ENTRY IS CURRENTLY UNDER DEVELOPMENT. IT IS NOT USABLE YET

To use commands you created on SiriAPI, you will need to change them to the new format. You can find a full example of the command definition in SiriAPI [here](https://github.com/HcDevel/Siri-API/blob/master/commands.py).

In SirAPI keywords were defined like this:
```python
self.keywords.append({'find': [['*', 'hello', '*', 'you', '*'], 'hello'], 'call': 'hans'})
```