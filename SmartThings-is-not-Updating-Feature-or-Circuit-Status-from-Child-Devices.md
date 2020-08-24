If you SmartThings installation is not correctly updating the PoolControll when you turn a Feature or Circuit On of Off from the SmartTHings devices, it may be a problem with the subscriptions for the SmartThings Child devices. 

To check this:

1. Go to [Locations](https://graph.api.smartthings.com/location/list)
2. Click "smartapps" for your location
3. Click the entry for "Pool Controller"
4. Check that each Feature and Circuit has an entry for componentOn and componentOff in the event Subscriptions.

![SmartThings Sample](https://raw.githubusercontent.com/bsileo/hubitat_poolcontroller/master/images/ST-SmartApps-Subscriptions-ScreenShot.png)