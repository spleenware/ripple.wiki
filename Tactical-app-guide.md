# Introduction

This app is focussed on team location awareness, but can also be used for text messaging.
There are a number of departures in the design of this app, and the Ripple firmware in the supporting radio unit, like:
* keys and contact details are now stored primarily in the Ripple DEVICE. While connected, the Android handset gets a temporary copy of some information from the device, but is not persisted.
* The Android app now operates even in the background, sending and receiving LoRa data (over Bluetooth) even when the screen is off.
* Team broadcasts are now supported. Text messages can be broadcast to your whole team, and your location is automatically broadcast. Only team members who have scanned your QR exchange code can decrypt your broadcasts.
