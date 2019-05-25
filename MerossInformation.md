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
/appliance/(unique device number)/subscribe

The device posts information and status to:
/appliance/(unique device number)/publish

The flow of communication is a MQTT message to the device and a acknowledgement, followed by a status post. Here is a example flow:


**_/appliance/1712281825467829030134298f151c4a/subscribe_**

_header: object_

	_from: "/appliance/HaPi/MeRossDriver"_

	_messageId: "c6f84153be3df5a265d3d46c6b5425bc"_

	_method: "SET"_

	_namespace: "Appliance.Control.ToggleX"_

	_payloadVersion: 1_

	_sign: "e023823e71876a7e74b53ccf787b5b69"_

	_timestamp: 1558365723_

_payload: object_

	_togglex: object_

		_channel: 1_

		_onoff: 1_


**_/appliance/HaPi/MeRossDriver_**

_header: object_

	_messageId: "c6f84153be3df5a265d3d46c6b5425bc"_

	_namespace: "Appliance.Control.ToggleX"_

	_method: "SETACK"_

	_payloadVersion: 1_

	_from: "/appliance/1712281825467829030134298f151c4a/publish"_

	_timestamp: 1558365715_

	_timestampMs: 197_

	_sign: "2044e9703c7c0a7cdd1340469f855ba8"_

_payload: object_

	_empty_


**_/appliance/1712281825467829030134298f151c4a/publish_**

_header: object_

	_messageId: "25f3c9539e108c9f9368ff866a1780d3"_

	_namespace: "Appliance.Control.ToggleX"_

	_method: "PUSH"_

	_payloadVersion: 1_

	_from: "/appliance/1712281825467829030134298f151c4a/publish"_

	_timestamp: 1558365715_

	_timestampMs: 247_

	_sign: "44f0199cf8a9165cbf4846a75f454e5c"_


_payload: object_

	_togglex: object_

		_channel: 1_

		_onoff: 1_

		_lmTime: 1558365715_


***

## The connection requirements...
