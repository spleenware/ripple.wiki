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
![](https://lh3.googleusercontent.com/1hbCkCn4E_qy-0XgJXWdZKcs_0mytXkdft9DV6Zi2htbLR_wcgnGfQ6L9TQtmbqbxG0=w2880-h1468-rw)

The 'Home' node should always have an ID of 1, and represents you the admin.
You can import other Messenger app users by scanning their QR code, just like in the Messenger app. (tap on the 'SCAN' menu in the top actionbar)
For Repeater, Sensor or GPS Tracker nodes, tap on the 'NEW' menu in the actionbar to define a new node.

