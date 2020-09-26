# Introduction

This app is focussed on team location awareness, but can also be used for text messaging. The app is a companion to the Ripple Tactical radios (pictured) below. There will be instructions for making a DIY version coming soon, but you can also order pre-made units by emailing admin@spleenware.com

![](https://github.com/spleenware/ripple/blob/master/tactical-feature.jpg)

## Setup

When you first run the app, you need to enable the required permissions and enable Bluetooth.
Then, you need to pair the Ripple Tactical radio with your Android handset.
Next, select the 'Choose..' button in the app:

![](https://github.com/spleenware/ripple/blob/master/tactical-start.png)

If pairing was successful, you should see the 'Ripple Device' listed in the screen below:

![](https://github.com/spleenware/ripple/blob/master/tactical-choose.png)

Tap on the 'Ripple Device' item in the list, then enter the ID and name you will be using:

![](https://github.com/spleenware/ripple/blob/master/tactical-setid.png)

Each member of the team must pick a unique numeric ID, between 1 and 250, and a display name.

## Connecting

To start a new session, make sure the radio is turned on, then click the CONNECT button.
You should then see the main Map screen:

![](https://github.com/spleenware/ripple/blob/master/tactical-map.png)

## Adding Team Members

Tap on the 'team' icon on the toolbar, to enter the team screen. Initially, this will be empty. Here you can 
exchange contact details, including you public encryption keys, with other Ripple Tactical users. Tap on the 'share' icon
in the toolbar to show your QR exchange code. Likewise, tap on the '+' icon to scan another user's QR code, and add them to your team.

![](https://github.com/spleenware/ripple/blob/master/tactical-team.png)

## Technical Notes

There are a number of departures in the design of this app, and the Ripple firmware in the supporting radio unit, like:
* keys and contact details are now stored primarily in the Ripple DEVICE. While connected, the Android handset gets a temporary copy of some information from the device, but is not persisted.
* The Android app now operates even in the background, sending and receiving LoRa data (over Bluetooth) even when the screen is off.
* Team broadcasts are now supported. Text messages can be broadcast to your whole team, and your location is automatically broadcast. Only team members who have scanned your QR exchange code can decrypt your broadcasts.
