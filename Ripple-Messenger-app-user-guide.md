# Introduction

The messenger app provides the user interface for the Ripple LoRa devices. It supports connecting the devices either using a USB-OTG cable, or over Bluetooth.

Typically, you use the app in a private group, say on a camping trip. You need to coordinate amongst the group and assign each user a unique user-id, which is a number between 1 and 254. You also should set a unique display name, which other users will see, but this is not mandatory.

## Public Key Encryption

Once you complete the setup, a key-pair will be saved on your handset. When you share your contact details with other users in your group, your id, name and public key are copied over. The private key portion stays on your handset. This enables 256-bit ECC encryption between any two users, so that no one can snoop on messages sent.
