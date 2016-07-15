# Overview
The way that the whole thing works is all quite complicated so this is here to try to explain it. 
## Upload
The basic way that it all works is:
* Sensor information from a raspberry pi is given to a LoraWAN radio
* After a set time period the radio sends this data to a gateway
* The gateway then passes this data to TTN who store and combine this data with other sources
* There is then a server running some PHP that subscribes to the data from TTN
* It then stores this data in a Mongo database
* There is then another piece of php (along with HTML CSS etc) that shows that data in a user friendly way on a website. 

## Download
Downloads are need to instruct the pi of new user parameters such as: time intervals, types of data to collect etc.
The way that this works is:
* The user will set up new parameters for the pi with the web client.
* This will then be sent down the chain until it reaches TTN where it halts.
* When TTN receives a message from desired recipient of the parameters, it will pass them to the gateway that the pi is connected to and then forwarded to the pi via the LoraWAN radio. It does because the LoraWAN radio will only listen for messages for a short period after it has sent a message.
* The pi will then receive the new parameters, identify them as parameters and then change the way it operates to fit them.

# Diagram
Here is a diagram of the whole network. It also includes a sequence of each of the programs that are run at each stage on the left hand side.

![](https://s32.postimg.org/ktji3gobp/Network_Design_1.png)