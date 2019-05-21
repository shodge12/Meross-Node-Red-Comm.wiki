## How the Meross Devices work...

**High Level Overview**
***

When first powered up (or when caused to re-set manually), the Meross devices are in pairing mode.  When in this mode, the Meross device becomes a WiFi AP with a address of 10.10.10.1.  After joining the device is expecting initialization of the following parameters:


_MQTT Server_

_Security Key_

_Local WiFi SSID_

_Local WiFi Password_


These items are set via typical http Post methods to the device.

***

Assuming the device successfully connects to the local WiFi AND then connects to the local MQTT server, the device will be available to talk MQTT messages.

You talk to the devices on the topic:
/appliance/<unique device number>/subscribe

The device posts information and status to:
/appliance/<unique device number>/publish

The flow of communication is a MQTT message to the device and a acknowledgement, followed by a status post. Here is a example flow:

/appliance/1712281825467829030134298f151c4a/subscribe 

header: object
	from: "/appliance/HaPi/MeRossDriver"
	messageId: "c6f84153be3df5a265d3d46c6b5425bc"
	method: "SET"
	namespace: "Appliance.Control.ToggleX"
	payloadVersion: 1
	sign: "e023823e71876a7e74b53ccf787b5b69"
	timestamp: 1558365723

payload: object
	togglex: object
		channel: 1
		onoff: 1


/appliance/HaPi/MeRossDriver

header: object
	messageId: "c6f84153be3df5a265d3d46c6b5425bc"
	namespace: "Appliance.Control.ToggleX"
	method: "SETACK"
	payloadVersion: 1
	from: "/appliance/1712281825467829030134298f151c4a/publish"
	timestamp: 1558365715
	timestampMs: 197
	sign: "2044e9703c7c0a7cdd1340469f855ba8"

payload: object
	empty

/appliance/1712281825467829030134298f151c4a/publish

header: object
	messageId: "25f3c9539e108c9f9368ff866a1780d3"
	namespace: "Appliance.Control.ToggleX"
	method: "PUSH"
	payloadVersion: 1
	from: "/appliance/1712281825467829030134298f151c4a/publish"
	timestamp: 1558365715
	timestampMs: 247
	sign: "44f0199cf8a9165cbf4846a75f454e5c"

payload: object
	togglex: object
		channel: 1
		onoff: 1
		lmTime: 1558365715