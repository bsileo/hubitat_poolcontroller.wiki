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
1. Stop the Pool Controller
2. Edit config.json
3. Change the logging level to "silly" or similar...
```
    "app": {
      "enabled": true,
      "level": "silly",
      "captureForReplay": false
    }
```
4. Restart the Pool Controller and review the logs
5. You should see log messages showing events going to your hub like these:
```
3|poolCont | verbose: Sending [temps] request to SmartThings/Hubitat: {"headers":{"CONTENT-TYPE":"application/json","X-EVENT-TYPE":"temps"},"host":"192.168.2.128","port":39500,"method":"NOTIFY","path":"/notify"}
3|poolCont | verbose: Sending [temps] request to SmartThings/Hubitat: {"headers":{"CONTENT-TYPE":"application/json","X-EVENT-TYPE":"temps"},"host":"192.168.2.106","port":39501,"method":"NOTIFY","path":"/notify"}
3|poolCont | verbose: Sending [temps] request to SmartThings/Hubitat: {"headers":{"CONTENT-TYPE":"application/json","X-EVENT-TYPE":"temps"},"host":"192.168.2.170","port":39501,"method":"NOTIFY","path":"/notify"}
3|poolCont | verbose: Sending [controller] request to SmartThings/Hubitat: {"headers":{"CONTENT-TYPE":"application/json","X-EVENT-TYPE":"controller"},"host":"192.168.2.128","port":39500,"method":"NOTIFY","path":"/notify"}
3|poolCont | verbose: Sending [controller] request to SmartThings/Hubitat: {"headers":{"CONTENT-TYPE":"application/json","X-EVENT-TYPE":"controller"},"host":"192.168.2.106","port":39501,"method":"NOTIFY","path":"/notify"}
3|poolCont | verbose: Sending [controller] request to SmartThings/Hubitat: {"headers":{"CONTENT-TYPE":"application/json","X-EVENT-TYPE":"controller"},"host":"192.168.2.170","port":39501,"method":"NOTIFY","path":"/notify"}
```

## Check the Logs on the Pool Controller device in Hubitat:

1. Open the Hubitat page for the Pool Controller device. 
2. Change the IDE Logging level to Debug or Trace
3. Review the output in the logs to look for 
```
Got ON request from ....
Got OFF request from ...
```

# Check the Logs on the Pool Controller device in SmartThings:
1. Open the IDE page for the Pool Controller device. 
2. Change the IDE Logging level to Debug or Trace
3. Review the logs to look for output like:
```
Got ON request from ....
Got OFF request from ...
```



