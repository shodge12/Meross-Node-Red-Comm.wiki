## So, why do we need a driver???
Talking to Meross devices is complicated.  Its a long command which requires a signature involving a private key.  To get the device on your MQTT broker, you have to issue commands to set the private key along with other local information.  Once everything is in place, signing all outgoing messages is the biggest hassle.  The other issue is the size of the uniqueID; its a 32 character random hex string.

## So what do we want for a driver?
1.  We need to shorten the UniquieID
2.  On / Off / Dim commands should be real easy and short...
3.  No message signing....
4.  It would appear as new topics in the MQTT broker....

## Driver Specification

### Driver IDs
Each Meross device can have multiple controls.  For simplicity, I have limited the number to be a single digit.  The drivers uniqueID for each Meross device takes the format <Least Significant 5 digits of the Meross UniqueID> <0> <Channel Number>.  This creates a 7 digit DriverID.

**Example:** 
This is a actual topic to send commands to a Meross Device [assume channel 0 (single item)]
/appliance/1712281825467829030134298f1**51c4a**/publish

The equilivilant driver topic to send to would be
/cmnd/51c4a00/POWER

### Topics
Commands are sent to:
/cmnd/<DrivverID>/POWER [To turn devices on or off]
/cmnd/<DrivverID>/DIM [To set the illumination level]

Status is returned from the devices on:
/stat/<DrivverID>/POWER [Status from devices on or off]
/stat/<DrivverID>/DIM [Status from devices - dim level]

### Topic Payloads

**POWER**
The Power topic has only one argument "onoff".  Here is a example:

/cmnd/51c4a01/POWER {"onoff":1}

**Dim**
The Dim topic has only one arguement "dim".  Here is a example:

/cmnd/9679100/DIM {"dim":29}

