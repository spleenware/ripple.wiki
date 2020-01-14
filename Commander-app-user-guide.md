## Ripple Commander app
This app is intended for the admin of a private IoT sensor network who wishes to setup a mesh network, or configure repeater nodes for use with Ripple Messenger users.

Download from Google Play:  [https://play.google.com/store/apps/details?id=com.spleenware.deviceprovision](https://play.google.com/store/apps/details?id=com.spleenware.deviceprovision)

Once installed, there are TWO Android launcher icons:
1. Device Provision - this is for defining your nodes, changing configuration and settings, and actually programming the devices themselves (over USB)
2. Ripple Commander - the main UI, for monitoring the network nodes, viewing alerts, and starting/stopping GPS tracker nodes.

The Commander app currently only uses USB OTG for connecting to Ripple devices. While in the main UI, you need to have a Ripple device attached with one of the USB firmware binaries (the 'Pager or Repeater' build type).

While in the Device Provision UI you only connect a Ripple device once you are ready to program it. So, once you've defined a Repeater, for instance, ie. assigned an ID, set any config params, you would then need to program those settings into the device.

## Device Provision
The main screen lists the various nodes defined in your network, and looks like this:
![](https://lh3.googleusercontent.com/1hbCkCn4E_qy-0XgJXWdZKcs_0mytXkdft9DV6Zi2htbLR_wcgnGfQ6L9TQtmbqbxG0=w320-rw)

## About Groups

At the top of the list is a 'Group ID' selector, and a 'pencil' icon. You can actually define and program _multiple_ networks, each with a unique group ID. By default, group ID zero is selected.

Tap on the pencil icon to change settings for the entire group. At present this is just the LoRa frequency you wish to use.

## Defining Nodes

The 'Home' node should always have an ID of 1, and represents you the admin.

You can import other Messenger app users by scanning their QR code, just like in the Messenger app. (tap on the 'SCAN' menu in the top actionbar)

For Repeater, Sensor or GPS Tracker nodes, tap on the 'NEW' menu in the actionbar to define a new node. In the next screen, enter a unique ID (2..254), a name, and select a Device Role (A new, randomized encryption key-pair will have automatically been generated for this node). The '...' button is for changing the node's configuration. For repeaters, this will be just the Transmit power level. For GPS Tracker nodes, you can also set how much movement needs to be detected before the location will be transmitted. For Sensors it is much more complicated, and will be covered in a separate section.

Tap on 'SAVE' in the actionbar once you are done. This just saves the _definition_ of the node on the Android handset. You will next need to actually program these settings into an appropriate Ripple device.

## Programming the devices

In the Device Provision screen, there will be little 'computer chip' icons next to the nodes that can be programmed. Tap on these to enter the 'Program Device' screen. The Ripple compatible device will need to have an appropriate firmware already flashed to it. For Repeater nodes, the default 'Pager or Repeater' builds should have been used. For Sensor nodes, the Sensor firmware. And for GPS Tracker nodes, the GPS Tracker firmware should have been flashed.

The Program process should detect if the firmware is invalid an show an error if there is a mismatch.

Connect the target Ripple device via USB, then tap the 'Program' button. (NOTE: for GPS Tracker nodes, there is currently a glitch where the GPS receiver will take anywhere up to about 10 seconds to initialize. The USB connection won't be active until that initialization completes, so wait a bit, until tapping 'Program')

What actually happens here is that the device will receive its ID, config, and will also obtain an encryption shared secret for communicating with Node 1. These are all persisted in the device's EEPROM, so will survive reboots.

## Monitoring the network

In the main UI, from the 'Ripple Commander' launcher icon, you will see three tabs: Home, Map, and History. In Home is a list of other nodes (excluding yourself, ie. 'Home'). In Map tab, you will see a Google Map, with live GPS Tracker locations (in red), and whatever GeoFence regions you have defined. (in green) The History tab shows a list of alerts that have been generated in the network (eg. GPS Tracker geo-fence alerts, or triggered Sensor alerts).

### Sensor Nodes

Tap on the item in the Home list to see the current status of the sensor. If it cannot be reached the RSSI field will eventually show 'Timed Out'. Otherwise the current battery level, and sensor value will be displayed.

### GPS Tracker Nodes

This will show similar information as above, but will display current geo-location as lat/long, plus have three radio buttons for enabling/disabling the tracking of the device.
* OFF - will turn tracking off
* LIVE TRACK - will turn on tracking and show location in the Map tab
* GEO FENCE - will turn on tracking, but in geo-fence mode. This does not show current location in Map, but will generate Alert messages on the device entering or exiting the select Geo Region.

### Repeater Nodes

For these you can just monitor the current battery level (and whether the device is actually reachable/online)
