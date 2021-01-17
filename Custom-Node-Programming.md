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

```c
  if (!mesh.begin(&Serial1, NODE_ID, NODE_GROUP, NODE_NAME, prv_key, pub_key, LORA_FREQUENCY, SPREADING_FACTOR)) {
    Serial.println("Mesh.begin() failed");
    haltFlash(2);
  }
```

This first step, in setup(), initialises the RippleMesh helper, specify the Uart to use (Serial1), the ID of this node, and finally the radio parameters to use (frequency and spreading-factor).

```c
  if (!mesh.addContact(HOME_ID, "Home", "0000797E8D028622EF225C934BFA1033EF934E8EA6FBDE41C970FDC565D10000")) {  // enter the public key of the other node here
    Serial.println("Mesh.addContact() failed");
    haltFlash(3);
  }
```

The above setup, also in setup(), needs to be invoked for each other node this node will need to send to OR receive messages from. Normally, this is done via QR codes, but for this custom programming, you will need to type in the details yourself (id, name and public key). In Ripple Messenger, for example, you go to the **Setup** screen to obtain these details.

## The main loop

The only method you **must** call is the RippleMesh.receive(), so that various resources are checked and freed. The receive() method also will indicate if either an ACK or a message was received.

ACK's are simple acknowledgements that a message you sent was received. When you send a message, the Ripple board will return back a unique 32-bit CRC, and if this same CRC is received (in an ACK), then you can be sure the message was received.

Text message sends can be re-tried, and the helper code provides an easy to use set of methods for doing this. This involves a sequence like so:
* RippleMesh.createSender() 
* RippleMesh.trySend()
* RippleMesh.trySend()
* ...
* RippleMesh.receive(), and RippleMesh.isPendingAck() returns true.

Or, the sequence can be that the trySend()'s fail, with the maximum retries being reached.

```c
void loop() {
  MeshMessage msg;
  if (mesh.receive(msg)) {
    if (msg.from == FROM_ACK) {
      // process incoming Ack
      if (sender.to != 0 && mesh.isPendingAck(msg.timestampOrCrc, sender)) {
        // Yay, we got an ack that our send was received
        sender.to = 0;  // stop retries
      }
    } else {
      // TODO: process incoming message
    }
  }

  if ((unsigned long) (millis() - last_time) > TIMER_INTERVAL) {
    last_time = millis();

    int sensor_value = analogRead(SENSOR_ANALOG_PIN);
    char text[64];
    sprintf(text, "Sensor reading now %d", sensor_value);

    sender = mesh.createSender(HOME_ID, millis() / 1000, text);
    next_attempt = 0;
  }

  if (sender.to != 0 && millis() > next_attempt) {
    if (mesh.trySend(sender)) {
      // success, we now wait for an Ack
      next_attempt = millis() + mesh.calcExpoBackoffDelay(sender);  // schedule our next send attempt
    } else {
      // max retries reached, send failed
      sender.to = 0;    // cancel send
    }
  }
}
```
## External Libraries

Add this library:  https://github.com/OperatorFoundation/Crypto
