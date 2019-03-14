# Welcome to the ArdruinoShenanigans wiki!



## Hestia
Hestia is an Arduino Based Health Project that provides real-time body temperature and ECG data in a portable and easy to access manner.

_**Stuff Required:**_
* Wemos D1
* DS18B20 Temp Sensor
* AD8232 ECG Sensor
* A Usual 9 volt DC Adapter

## UpLight

UpLight works as a middle interface between standard non smart electric devices and smart home control solutions such as Google Home and Alexa. With the help of esp8266 bsed microcontroller. This is a very basic project based on Blynk Libraries.

_**Stuff Required:**_
* Wemos D1
* A 2/4 Channel Relay
* A Usual 9 volt DC Adapter

_IFTTT Process (For Google Assistant/Alexa):_
First of all, we need a project on blynk with a button to control, for UpLight I'm using a Relay.
Then download IFTTT from Google Play Store 
Now open IFTTT, and Creat a new Applet. 
in the if this then that format, for "this" use google assistant or Alexa as trigger and complete the process.
now for “that” part find “Webhooks” and then “make a web request”.
Now the URL you need to put for ON is

http://188.166.206.43/5b8536d9c241404b8cc8eef0ce4a8d07/update/D5?value=0

here D5 is the pin we connected our relay to.
Also I used Blynk IP for india, Feel Free to use your country's ip if you happen to be in a different region. you can Ping Blynk's website to get the ip
after you have your link paste it into URL on IFTTT, choose the method to “GET”, the “Content Type” to “application/json” 

Repeat this Process for OFF Url
http://188.166.206.43/5b8536d9c241404b8cc8eef0ce4a8d07/update/D5?value=1

Now save all, call your assistant and ask her for the phrase.

_Shortcuts Process (IOS 12 Required):_

Download and Open the Shortcuts app in your iPhone.
Creat new shortcut and the Select URL (Under the Web Section) as your starting action.
put the on URL in the URL field.
http://188.166.206.43/5b8536d9c241404b8cc8eef0ce4a8d07/update/D5?value=0
and then Select Get Contents of the URL as the next Action.
Add a Phrase for Siri to launch this shortcut. 
and Repeat the Process for the off URL.

and Voila.



