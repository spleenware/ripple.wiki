# Introduction

The messenger app provides the user interface for the Ripple LoRa devices. It supports connecting the devices either using a USB-OTG cable, or over Bluetooth.

Typically, you use the app in a private group, say on a camping trip. You need to coordinate amongst the group and assign each user a unique user-id, which is a number between 1 and 254. You also should set a unique display name, which other users will see, but this is not mandatory.

![](https://lh3.googleusercontent.com/E7L8E1cEUK27Qp9iItbPKO9JcnjIxSEkCMTUVlsZkniYs0BoiY5acdWusIWPEdBPxKQ=w1440-h620-rw)

## Public Key Encryption

Once you complete the setup, a key-pair will be saved on your handset. When you share your contact details with other users in your group, your id, name and public key are copied over. The private key portion stays on your handset. This enables 256-bit ECC encryption between any two users, so that no one can snoop on messages sent.

Private keys are never stored on the Ripple devices, so you can actaully have a pool of Ripple devices, say amongst a school group, where each user can use any of the devices. Once the Ripple device is turned off, all of the contact information and queued messages are lost. (but, are kept on the handset, of course)

## Preferences Screen

Here you setup the connection type for the Ripple device, and also (in the **Advanced** section) whether your group will be using custom radio settings (frequency and spreading factor)

![](https://github.com/spleenware/ripple/raw/master/messenger-prefs.png)

NOTE: you can now opt to use a 'Post Office' node, which is a dedicated Repeater node which has been configured to hold virtual 'mailboxes' for each user. You need to scan the QR code of the Repeater node. The Ripple Commander app must be used to obtain this code, and to setup the Repeater. You must also have the admin use the 'Create Mailbox' action in the Commander app, to setup your virtual mailbox.

The benefit of the mailboxes is that other users can send you messages even when your device is switched off. Once you turn on your device, it will automatically contact the Repeater node, and if any messages are queued, they are downloaded.

### Bluetooth LE

There is currently still a bug with this connection type.

### Bluetooth Classic

Follow these steps:
* Make sure no other Ripple devices are switched on! ie. pair your device in isolation, otherwise you could be pairing to some other device.
* Go to the Bluetooth Settings in the handset's system preferences (typically under **Connected Devices**), then tap on **Pair new device**. Select **Ripple:xx** from the list.
* Go back to the Ripple Messenger app, back to the Preferences screen, and select the Bluetooth Classic option. The tap on **Choose Device** button, and tap on the 'Ripple Device' in the list.

### USB On-The-Go

This option is quite simple. Once selected, whenever you plug in the Ripple device it should start the connection. You will, however, be prompted by the Android system to accept the permission to connect with the peripheral. It's recommended to tick the 'Always use this app' checkbox, so that you won't be asked again. Also, this will add the benefit of auto-launching the Ripple Messenger app whenever you plug the device in.

## Connection Status

At any time you should be able to note whether the app has managed to connect to the Ripple device by looking at the icon on the toolbar immediately to the right of the 'Ripple' title:

![](https://github.com/spleenware/ripple/raw/master/messenger-toolbar.png)

The grayed-out Bluetooth icon means the connection has dropped out. This changes to solid white when a connection has been re-established.

## Exchanging contact details

To get started with your group, you need to exchange contact details with the users you wish to communicate with. There is now a special chat room supported by the app, which you enter by tapping on **EXCHANGE** on the app's toolbar. You will be prompted for a 4-digit pin, which other users must also type in.

![](https://lh3.googleusercontent.com/o18BJceLjOuOKjKrjKaTXUV5FZj0J6RYPDxC2As79bL9HhR6sIV-oIXjAdFBnhOcaw=w1440-h620-rw)

A temporary chat room will be created. Here you can share your contact details with the group by tapping on the **SHARE ME** button on the toolbar. You should see other users' details coming in. Just tap on each one to import into your app's contacts.

## NEW: Low Power Ripple Device

The low power (stand-by optimised) Ripple device has a few differences you need to be aware of. When you first power it on, there will be a screen like below:

![](https://github.com/spleenware/ripple/raw/master/bt-lp1.jpg)

The 'Device is not configured' means the device has not yet made a connection with the Android handset and received your ID and contacts list. The 'X' in the top-left means there is currently no Bluetooth connection. The 'Ripple:xx' is the bluetooth name you should look for during the Bluetooth Pairing step.

Once the Ripple Messenger app has connected you should see the screen change to like so:

![](https://github.com/spleenware/ripple/raw/master/bt-lp2.jpg)

The 'ID: x' should indicate your unique ID within your group, and the top-left should show the 'connected' icon.  Also, if the device has received messages while your Android device is disconnected (ie. the Messenger app is in the background, OR the Android itself has its screen off) you should see an inbox message counter inside a box on the right-hand side of the screen. 

If you are using the app and notice the Connection Status (as noted above) still shows disconnected, you will need to first press the 'screen on' hardware button to the right of the screen on the Ripple device. The Bluetooth connection can **only** be established if the device is awake! While in deep sleep, the Bluetooth connection is dropped.
