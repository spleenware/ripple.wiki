The Arduino communicates over a fairly simple serial protocol, either via USB or Bluetooth.

Also, the protocol is text-based, rather than binary, with each command or response terminated by a NEWLINE character.

## App -> Arduino

**Set Identity** 
> i{id},{group-id}

{id} is the decimal ID of this node, between 1..254.
{group-id} is the decimal group this node is in (1..254)

**Set Realtime Clock**
> c{UTC-time-in-millis-div-100}

This is to give the Arduino an RTC value.

**Add or Update a 'Friend'**
> f{id},{hex-shared-secret}

This stores the given ECC shared secret (64 hex chars) for the given friend/node. {id} is decimal node number (1..254)

**Poll For Messages**
> p

If any incoming messages have been queued, then the TOP of the queue message will be encoded in response. (but NOT deleted from queue)

**Delete TOP of Message Queue**
> d

Removes the TOP message in the incoming message queue.

**Send a Datagram**
> r{to-id},{hex-bytes-payload}

{to-id} is the decimal ID of destination node. {hex-bytes-payload} is the raw packet contents to send, encoded in hexadecimal. (Uppercase A..F)

**Send a Text Message**
> t{to},{msg-id},{seq-no},{message-text}

{to} - the destination node, in decimal
{msg-id} - the unique message Id (32-bit), in decimal
{seq-no} - for retries, increment this from 0..n
{message-text} - the plain text of the message



