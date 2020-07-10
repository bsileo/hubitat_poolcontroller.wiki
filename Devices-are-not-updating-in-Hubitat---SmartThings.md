If you are not seeing updates from changes made in the Pool Controller, such as Circuit or feature showing the wrong state, review the troubleshooting steps below.

## Setup the event Interface:
Enable the Event interface on the poolController to push updates to the hub. 

1. Stop the PoolController
2. Edit config.json
3. Look for a section like the following in config.json and make the appropaite changes to set the Host, Port (39500 for SmartThings, 39501 for Hubitat, and set Enabled to true):
```
 "smartThings": {
        "name": "SmartThings",
        "enabled": true,
        "fileName": "smartThings-Hubitat.json",
        "globals": {},
        "options": {
          "host": "10.0.0.39",
          "port": 39501
        }
```
4. restart the Pool Controller 
5. Check the logs - you should see this in the logs:
`1|poolController  | info: Init http interface: SmartThings/Hubitat`

## Check the Logs on the Pool Controller side:

## Check the Logs on the Pool Controller device in Hubitat:

1. Open the Hubitat page for the device. 
2. 


# Check the Logs on the Pool Controller device in SmartThings:


