The Arduino communicates over a fairly simple serial protocol, either via USB or Bluetooth.

Also, the protocol is text-based, rather than binary, with each command or response terminated by a NEWLINE character.

## App -> Arduino

**Set Identity** 
> i{id},{group-id}

