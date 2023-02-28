# Introduction

This app is focussed on team location awareness, but can also be used for text messaging. The app is a companion to the Ripple Tactical radios (pictured) below. (Download from [Google Play](https://play.google.com/store/apps/details?id=com.spleenware.tactical)).

There are instructions for making your own, or you can order pre-made units here:
[https://rippleradios.wordpress.com/](https://rippleradios.wordpress.com/)

![](https://github.com/spleenware/ripple/blob/master/tactical-feature.jpg)

## Setup

When you first run the app, you need to enable the required permissions and enable Bluetooth.
Then, you need to pair the Ripple Tactical radio with your Android handset.

When you power on the radio, you should see a status screen like below. Take note of the Bluetooth name of the device 'Ripple:xx', and do the pairing in the Android Settings:

![](https://github.com/spleenware/ripple/blob/master/tactical-device-status.jpg)

<table width="100%" border="0px">
<tr>
<td><img src="https://github.com/spleenware/ripple/raw/master/tactical-start1.png" /> </td>
<td valign="middle"> Next, select the 'Bluetooth..' button in the app. (alternatively, if you are setting up a USB-OTG radio module, select 'USB-OTG' button.)</td>
</tr>

<tr>
<td><img src="https://github.com/spleenware/ripple/raw/master/tactical-choose.png" /> </td>
<td valign="middle"> If pairing was successful, you should see the 'Ripple:xx' listed in this screen</td>
</tr>

<tr>
<td><img src="https://github.com/spleenware/ripple/raw/master/tactical-setid.png" /> </td>
<td valign="middle"> Tap on the 'Ripple Device' item in the list, then enter the ID and name you will be using</td>
</tr>

</table>

Each member of the team must pick a unique numeric ID, between 2 and 250, and a display name.
You can also specify a custom radio frequency and spreading factor for the device. 
NOTE: the whole team must be using the same frequency and spreading factor.

## Connecting

To start a new session, make sure the radio is turned on, then click the CONNECT button.
You should then see the main Map screen:

![](https://github.com/spleenware/ripple/blob/master/tactical-map.png)

## NEW: team sidebar

Tap on the small tab on the left-hand side to open the team sidebar. Here will be a list of your team, with name and some status info for each. Tap on a team member to compose a direct message to them.

If a team member's Android is disconnected, and just heartbeat data is being sent, you will see their sidebar item is faded. Once they reconnect their handset and GPS data is flowing, then they are rendered solid again.

![](https://github.com/spleenware/ripple/blob/master/tactical-sidebar.png)

## Adding Team Members

Tap on the 'team' icon on the toolbar, to enter the team screen. Initially, this will be empty. Here you can 
exchange contact details, including you public encryption keys, with other Ripple Tactical users. Tap on the 'share' icon
in the toolbar to show your QR exchange code. Likewise, tap on the '+' icon to scan another user's QR code, and add them to your team.

**NEW**: You can now scan the QR code of a dedicated GPS Tracker device, and monitor the location of these devices. You cannot send messages to these, as they have no UI/Android connected. Also, you MUST flash the GPS Tracker device with the latest firmware, and configure it in the Ripple Commander app with the '**Broadcast to team**' option checked.

![](https://github.com/spleenware/ripple/blob/master/tactical-team.png)

## Sending Messages

You can either send direct messages, by tapping on a user's pin then on the popup window, or you can broadcast to whole team, by tapping on the icon in the toolbar.

If you want to also attach a map location you can now long press a location on the map. You should see a confirmation at the bottom saying "**Map location added to clipboard**". Now bring up either the direct or broadcast message send popup, type a message like "meet here" then use the normal Android paste operation (long press on the message textbox then select 'Paste'). You should see a "**geo:**..." coordinate appended to your text.

When you receive a message with a map location attached, you should see the message bubble with a link "**Show on Map**". Tap on this link to center the map to the provided location. There should also be a gray pin at the location.

## NEW: Handsfree operation

If you connect a wired headset to your Android, you should see the handsfree icon on the toolbar change. When the headset is detected, you can then issue voice commands, and incoming messages will be automatically spoken to you!

To start the voice command, press the play/pause button on your headset once. Wait for the confirmation beep, then speak. When finished, press  the play/pause button again. The default command is simply to broadcast a message. Other commands are prefixed by starting with "Hey Ripple..". Below are the currently supported voice commands:
* **Hey Ripple, replay|repeat**   - re-speak the last message received
* **Hey Ripple, where is** 'x'  - locate other user 'x' (distance and bearing from you is read out)
* **Hey Ripple, send to all|everyone**  - set mode to broadcast
* **Hey Ripple, send to** 'x'  - send following messages only to user 'x'

## Setting Preferences

On the menu on the toolbar, then '**Transmit Options...**' to see the Preferences dialog. 
This setting determines how often your location is broadcast to your team. This has 'High, Medium, Low' options:
* High: at least 5 meters, at least 4 seconds interval.
* Medium: at least 10 meters, at least 16 seconds interval.
* Low: at least 20 meters, at least 32 seconds interval.

**NEW**: The 'send periodic heartbeat' option will make the Ripple radio send status data even if there has been no movement, and even if the radio has lost Bluetooth connection with the Android handset. The period is 3 times the interval selected in the High/Medium/Low sensitivity option. So, for Medium, the heartbeat is sent every 48 seconds (3 x 16).

Other team members can see if your location is 'old', ie. if only heartbeat data is being received, by the map pin turning to gray. It turns back to your usual colour once your Android reconnects.

![](https://github.com/spleenware/ripple/blob/master/tactical_prefs.png)

You can also customise the map, by select the '**Map Type...**' menu. Options are: Normal, Satellite and Hybrid.

## The Radio Hardware

You can purchase and prepare the companion radio hardware yourself. The Ripple Tactical firmware runs on either of these boards:
* TTGO Lora32 v2.1: [Purchase link](https://www.digitspace.com/products/wireless-iot/lpwan/lora/lora32-v2-1-esp32-oled-0-96inch-ble-wifi-wireless-module-ip5306-915mhz?0304c1269e4c81b4)
* Heltec WiFi Lora 32 V2: [Product link](https://heltec.org/project/wifi-lora-32/)

## Flashing the firmware

If this is the first time you have connected these ESP boards to your computer, then you may need to download a driver from [Silabs](https://www.silabs.com/developers/usb-to-uart-bridge-vcp-drivers).

Download this repository, or Git Clone to your local computer. There are two firmware binaries, with these file names:
* RippleTactical.TTGO.bin
* RippleTactical.Heltec.bin

There is a very handy flashing tool you can install for flashing the firmware binaries to any of the ESP32 boards. Just install the ESPHome Flasher tool from [here](https://github.com/esphome/esphome-flasher/releases).

To flash the firmware you will need a standard USB cable, with a 'micro' (type B) connector.

It has a graphical interface, and you only need select the main .bin file (eg. RippleTactical-TTGO.bin), not the -partitions.bin file, select the serial port, and click the 'Flash ESP'.

If the firmware has been flashed successfully, you should see the 'Powered by Ripple' logo appear as it boots up.

## Power supply for the radio module

You can power the TTGO or Heltec boards either through the USB connector, ie. with any powerbank with USB output (eg. ones to 'top up' your smartphone) -OR- you can connect a 1S (3.7 volt) Lithium battery to the battery connector on the underside. 1S batteries are pretty common. The 18650 is popular, and has a capacity of anywhere between 2000 to 3000mAh. Will easily last a whole day, if not multiple days. Both the Heltec and TTGO boards have lithium charger circuitry, so you can just plug in the same USB cable you used for flashing to charge the attached lithium battery.

## Technical Notes

There are a number of departures in the design of this app, and the Ripple firmware in the supporting radio unit, like:
* keys and contact details are now stored primarily in the Ripple DEVICE. While connected, the Android handset gets a temporary copy of some information from the device, but is not persisted.
* The Android app now operates even in the background, sending and receiving LoRa data (over Bluetooth) even when the screen is off.
* Team broadcasts are now supported. Text messages can be broadcast to your whole team, and your location is automatically broadcast. Only team members who have scanned your QR exchange code can decrypt your broadcasts.
