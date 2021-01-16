If you need to create some custom sensor node, or something that just isn't covered by the existing node types and firmwares, then you can now create nodes which utilise the existing Serial Protocol which the Android apps use, but with your own micro controller connected over serial to any of the Ripple 'pager' boards.

This way, the Ripple board acts more like a modem, and your micro controller is the main logic.

See below for an example setup:
![](https://github.com/spleenware/ripple/blob/master/sub-controller.jpg)

In this example, the Xiao micro controller is powered from the Heltec's 5V out, and the TX/RX pins are 'crossed', from Heltec to Xiao board.
NOTE: at present you will need to use some LoRa board that breaks out the main USB Serial TX/RX pins. The Heltec and TTGO ESP32 boards provide this, but the Adafruit Feather does NOT seem to, unfortunately.

## How It Works

Essentially, your micro controller takes the role of an Android handset. As such, your micro controller is responsible for:
* establishing the ID of the node
* holding the ECC keypair for the node (which needs to be initially generated)
* setting up which other nodes this node will be communicating with

Once that is established, usually in setup(), the node just sends and receive text messages (up to 126 bytes in length).

## The ExampleSensor sketch

This [sketch](https://github.com/spleenware/ripple/tree/master/ExampleSensor) is configured just to interact with Node 1 (called 'Home'), sending it the temperature sensor reading every 60 seconds.
There is included 'helper' code, in the class **RippleMesh**. This provides easy to use methods for the basic setup, and sending and receiving messages.

```shell
  if (!mesh.begin(&Serial1, NODE_ID, NODE_GROUP, NODE_NAME, prv_key, pub_key, LORA_FREQUENCY, SPREADING_FACTOR)) {
    Serial.println("Mesh.begin() failed");
    haltFlash(2);
  }
```

This first step, in setup(), initialises the RippleMesh helper, specify the Uart to use (Serial1), the ID of this node, and finally the radio parameters to use (frequency and spreading-factor).
