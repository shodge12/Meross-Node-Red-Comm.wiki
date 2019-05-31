## Overview

The code walk is broken up across 6 major sections:
1. Initialization ([Top most row of nodes])
2. Meross Configuration (Auto Config...)
3. Meross Send Command (Local Meross / MQTT Testbench)
4. Status Driver (This is the Homeseer Driver Status Interface...)
5. Homeseer Command Interface (Homeseer Interface)
6. Debug (Debug Routines)

**1. Initialization**
The initialization routine starts by firing a packet each time Node-Red starts OR the flow is saved by a 'Deploy'.  This causes the following system parameters to be saved as flow variables:
```
MQTT Server
MQTT Port
Security Key
Local WiFi SSID
Local WiFi Password
MQTT_Server_From
```
The Local WiFi SSID and Password are obsecured via hash before transmitted to the Meross device.  The last nodes try and read a file saved version of the ids array.  On each modification of the array, a copy of the ids array is saved as a local file to handle power interruptions.


**2. Meross Configuration**


**3. Meross Send Command**


**4. Status Driver**


**5. Homeseer Command Interface**


**6. Debug**
