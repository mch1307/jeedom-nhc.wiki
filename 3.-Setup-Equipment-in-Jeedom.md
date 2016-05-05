## Jeedom Object (room)
Setup Jeedom object as room ("Lieux") have been setup in Niko, sharing the exact same name than the one defined in Niko Home Control.
Case is not sensitive.

![JeedomObject](http://i.imgur.com/szznCAk.png)


## Jeedom Equipment
Create new equipment of type Script
![](http://i.imgur.com/Ohi9azl.png) 
![](http://i.imgur.com/ZZWw6Is.png) 

![](http://i.imgur.com/xI7rhC2.png)

Now setup the different scripts that will allow the equipment to send commands and receive updates to/from the daemon. The script names must be etat - on - off and updState

1. "etat": info script: a script that will allow Jeedom to know that current state of the device:

2. "on": action script (http) will allow the daemon to switch device on

3. "off": action script (http) will allow the daemon to switch the device off

4.  "updState": action script that does nothing, but allows the daemon to update the state without sending a command
