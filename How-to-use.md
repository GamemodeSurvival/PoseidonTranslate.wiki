# Setup
In your messages.yml folder you would use this format:
```
language:
  MESSAGE_PLACEHOLDER: 'New Message'
```
For Example you may use:
```
english:
  TELEPORTMESSAGE: '&cYou are being teleported.'
spanish:
  TELEPORTMESSAGE: '&cEstás siendo teletransportado.'
```
You can add as many languages as you want and use any name you want for them, just make sure they all match up.
They are case-sensitive

# Hooking into other plugins

For this example we will be using essentials.
In your messages.properties file you will look for **teleporting**
Teleporting is the message being defined in essentials, it does not need to match our message placeholder
Change the line to look like this:
```
message: '[translate]MESSAGE_PLACEHOLDER[/translate]'
```
So for our example ours will look like:
```
teleporting: '[translate]TELEPORTMESSAGE[/translate]'
```
This will get the players set language, and send the message for that language. This plugin does not auto translate messages.