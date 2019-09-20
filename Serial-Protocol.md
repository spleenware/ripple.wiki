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

**Cancel Pending ACK**
> x{checksum}

After sending a text message, and presumably after a number of retries, the app must 'release' the pending ACK code manually, if it has now given up waiting for the ACK. (This is not needed if we DO actually receive the ACK, "A:" response)


## Arduino -> App

**Identity Response**
> I:{max-message-len},{firmware-ver}

Sent in response to the "i" (set identity) command.

**Message Queued For Sending**
> O:{checksum}

Sent in response to the "t" command if the message has been queued for sending over the mesh. {checksum} is the ACK code we need to look out for. (decimal, 32-bit)

**Unable to Queue Message**
> E:

The "t" command was not successful.

**Message/ACK Queue 'Tickle'**
> T:

These can arrive at any time, and is an indication that the app should now Poll ("p") the message/ACK queue.

**Friend Updated Response**
> F:{id}

Sent as a response to the "f" command, to indicate that the friend shared-secret has now been stored. {id} is the node ID in decimal, or 0 if an error occurred.

**Received ACK**
> A:{checksum}

This is in response to a Poll "p" command. It is up to app to send the "d" command to delete it from queue.
The destination node has sent back an ACK for a message we sent. {checksum} is the decimal, 32-bit code, which should match the one in the "O" response.

**Received Text Message**
> M:{from},{msg-id},{message-text}

This is in response to a Poll "p" command. It is up to app to send the "d" command to delete it from queue.

**Received a Datagram**
> D:{from},{rssi},{hex-bytes-payload}

These can arrive at any time, and are NOT queued/polled. So, if the app misses these, the datagram is lost.


