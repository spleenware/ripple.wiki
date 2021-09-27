## Ripple Commander app
This app is intended for the admin of a private IoT sensor network who wishes to setup a mesh network, or configure repeater nodes for use with Ripple Messenger users.

Once installed, there are TWO Android launcher icons:
1. Device Provision - this is for defining your nodes, changing configuration and settings, and actually programming the devices themselves (over USB)
2. Ripple Commander - the main UI, for monitoring the network nodes, viewing alerts, and starting/stopping GPS tracker nodes.

The Commander app currently only uses USB OTG for programming Ripple devices. While in the main UI, you need to have a Ripple device attached with either a USB or Bluetooth firmware binary (the 'Pager/Messenger' build type).

While in the Device Provision UI you only connect a Ripple device once you are ready to program it. So, once you've defined a Repeater, for instance, ie. assigned an ID, set any config params, you would then need to program those settings into the device.

## Device Provision
The main screen lists the various nodes defined in your network, and looks like this:
![](https://github.com/spleenware/ripple/blob/master/device-provision.png)

## About Groups

At the top of the list is a 'Group ID' selector, and a 'pencil' icon. You can actually define and program _multiple_ networks, each with a unique group ID. By default, group ID zero is selected.

Tap on the pencil icon to change settings for the entire group. At present this is just the LoRa frequency you wish to use, and the Spreading Factor. (higher is for longer range, but trade-off is it is slower)

## Defining Nodes

The 'Home' node should always have an ID of 1, and represents you the admin.

You can import other Messenger app users by scanning their QR code, just like in the Messenger app. (tap on the 'SCAN' menu in the top actionbar)

For ver 4+ firmwares, you now just plug in the device via USB-OTG cable, and a prompt will ask if you want to Add the device.

For older firmwares, tap on 'NEW' in the toolbar, and set the 'Role' dropdown to the correct device type.

In the next screen, enter a unique ID (2..254), and a name (A new, randomized encryption key-pair will have automatically been generated for this node). The '...' button is for changing the node's configuration. For repeaters, this will be just the Transmit power level. For GPS Tracker nodes, you can also set how much movement needs to be detected before the location will be transmitted. For Sensors it is much more complicated, and will be covered in a separate section.

Tap on the 'SAVE' button underneath once you are done. This just saves the _definition_ of the node on the Android handset. You will next need to actually program these settings into an appropriate Ripple device. If the device is connected properly via USB-OTG, a 'PROGRAM' button will appear where the 'SAVE' one was.

 (NOTE: for GPS Tracker nodes, there is currently a glitch where the GPS receiver will take anywhere up to about 10 seconds to initialize. The USB connection won't be active until that initialization completes, so wait a bit, until tapping 'Program')

NOTE: For GeoPager nodes, you must hold down button 'A' while powering up the module over the USB-OTG connection. The OLED screen should then show 'Program Mode'. In this mode, you can then do the device provision, as described above.

What actually happens here is that the device will receive its ID, config, and will also obtain an encryption shared secret for communicating with Node 1. These are all persisted in the device's EEPROM, so will survive reboots.

## Configuring GPS Trackers

NOTE: these options also apply to the GeoPager modules.

There are now quite a few different options which can be enabled for the GPS Tracker devices:

![](https://github.com/spleenware/ripple/blob/master/tracker-config.png)

The SOS feature is optional, and can also be configured to activate immediately ('on boot') for specialty devices which normally stay powered off, but are powered up on some external trigger.

NEW: The '**Broadcast to team**' checkbox is for when you want to use this device with the Ripple Tactical app, and have multiple users be able to monitor the location.

## Configuring Dedicated Repeaters

Follow the instructions above, ie. create the NEW node by plugging in the device with USB-OTG cable, but in the '...' config screen, make sure you check the 'Post Office' Enable checkbox, and enter some number for the 'maximum messages per recipient':

![](https://github.com/spleenware/ripple/blob/master/repeater-setup.png)

Then click 'SAVE' in the toolbar, then 'Save' button on next screen, then 'Program' to configure the repeater.

## Monitoring the network

**NOTE:*** All of the screens in this section assume you have connected a 'Home' Ripple radio to your Android. This will assume an ID of 1. The radio hardware can be any that are used with Ripple Messenger, and should be flashed with one of the Messenger firmwares (eg.  for the TTGO or Heltec boards, either Bluetooth or USB-OTG).

In the main UI, from the 'Ripple Commander' launcher icon, you will see three tabs: Home, Map, and History. In Home is a list of other nodes (excluding yourself, ie. 'Home'). In Map tab, you will see a Google Map, with live GPS Tracker locations (in red), and whatever GeoFence regions you have defined. (in green) The History tab shows a list of alerts that have been generated in the network (eg. GPS Tracker geo-fence alerts, or triggered Sensor alerts).

### Home Tab

You can now quickly see which devices have recently communicated by the small green dots over the new 'refresh' buttons. Tapping on these buttons sends a ping to the device. If a response is received the dot changes to green, otherwise a red dot.

![](https://github.com/spleenware/ripple/blob/master/commander-home.png)

### Map Tab

In the map tab you will see live locations of GPS Tracker devices, but you can now also 'pin' static devices like Repeaters and Sensors to the map, in case you have trouble finding them once deployed out in the wild. To do the 'pinning', just long-press on the map where you want to place a sensor/repeater, then select from the popup list:
![](https://github.com/spleenware/ripple/blob/master/map-pin-sensor.png)

### Sensor Nodes

Tap on the item in the Home list to see the current status of the sensor. If it cannot be reached the RSSI field will eventually show 'Timed Out'. Otherwise the current battery level, and sensor value will be displayed.

### GPS Tracker Nodes

This will show similar information as above, but will display current geo-location as lat/long, plus have radio buttons for changing the tracking mode of the device:
* STANDBY - will turn tracking off
* LIVE TRACK - will turn on tracking and show location in the Map tab
* GEO FENCE - will turn on tracking, but in geo-fence mode. This does not show current location in Map, but will generate Alert messages on the device entering or exiting the select Geo Region.
* LOGGER - will turn on tracking, but does not transmit location live, instead it logs location data on the device. You use the 'Download' button to download the accumulated location data.

### Repeater Nodes

For these you can monitor the current battery level (and whether the device is actually reachable/online) You can also put the repeater into STANDBY mode, which can put it into a low power mode to hibernate. NOTE: when you tap the 'ON' button it can take a few minutes until the repeater wakes from deep sleep to check for any pending mode changes.

### Repeater Post Office Feature - Mailboxes

Repeaters can now store and forward messages for users when their device is either off or unreachable. 

The diagram below illustrates the steps for setting up a new mailbox for a user. The user can either be using the Ripple Messenger app, or be using the standalone QWERTY pager device:

![](https://github.com/spleenware/ripple/blob/master/mailbox-setup-flow.jpg)

1. User shares their QR code, or shares using the Exchange chat room, with the admin using the Commander app.
2. Admin uses the 'Create Mailbox' action in the Commander app, then selects the user from list. The user's public key and ID are transmitted to the repeater, and the repeater creates a new virtual mailbox for that user.
3. On successfully creating the mailbox, the repeater sends a signal back to Commander app.
4. Commander then shares the QR code of the Repeater, or shares using the Exchange chat room, to the user. User adds this code/key to their profile, which then configures their app/device for Post Office forwarding.

