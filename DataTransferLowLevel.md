# Communication Protocol

## Fundamentals

The TI runs code at a fixed rate, mostly. But it does have interrupts and so must be treated like an asynchronious receiver when data is being sent to it. 

The RPi runs linux... far from an RTOS. And we want to allow for it to be acting like a file server, getting swamped occasionally be external network requests. So it must be treated like an asynchronious receiver as well.

This leaves us requiring a handshaking protocol. Most legacy protocols for hardware depend on certain hardware promises. However the RPi will be receiving directly on GPIO pins consumed by software. We will be latching the data so it is available to the RPi until it has been acknowledged. But we cannot establish a timing protocol that requires the acknowledgement in some fixed number of TI cycles. 

We have a goal of devising a solution that can be driven by the TI side so the RPi side buffers any data being sent back since it has the greater set of resources. 

## Looking at existing protocols, like serial handshaking:

0. XON and XOFF software flow control: Requires escape sequences... 
1. CTS and RTS signals: Requires on chip buffering. Not applicable.
2. Syn and Ack: (from tcp) requires counter to differentiate acks.
3. Strobe and Ack: (from PIO) Solitary Ack bit has a timing contraint.
4. Strobe and Ack and Busy: (from more PIO) I'm not 100% on the sequence of this yet. 

We did some work using something like pattern 0. We have a FIFO of length 1 in both directions, logically speaking. This just doesn't really work for this scale. We would have too many issues missing flow control in the data stream.

Again, looking at pattern 1, our buffer length makes this non-applicable. 

The concepts for pattern 2, are similar to pattern 4, I think. Fundamentally data is made ready, a signal is given that says the data is ready, that signal includes a message id in the form of a counter. When the data is handled by the receiver an ack signal echoing the message id is returned. The counter for message ids is only in the hardware scope, and should not be used to identify outside of handshaking. The counter also only has to be longer than the FIFO and then it can role over. Basically, you have to be able to tell that the ack is different than the previous ack. This approach could work well using 2 bit ack signal, 1 bit high, and a single bit counter. 

### Sequence of events for repeating bytes from TI to RPi (with each side using 2 bit syn or ack) 
```
| Event | TI Data Out | TI Control Out | RPi Control In | Notes                     |
|=======|=============|================|================|===========================|
| 0.a   | xx          | 00             | 00             | Start in RPi ready state  |
| 0.b   | xx          | 00             | 00             | RPi is polling for Syn 0  |
| 1     | 55          | 00             | 00             | Data is readied on the TI |
| 2.a   | 55          | 10             | 00             | Syn 0 is presented to RPi |
| 2.b   | 55          | 10             | 00             | TI is polling for Ack 0   |
| 3.a   | 55          | 10             | 10             | Ack 0 presented to TI     |
| 3.b   | 55          | 10             | 10             | RPi is polling for Syn 1  |
| 4     | 55          | 10             | 10             | TI readies same data      |
| 5     | 55          | 11             | 10             | Syn 1 is presented to RPi |
| 6     | 55          | 11             | 11             | Ack 1 presented to TI     |
| 7     | 55          | 11             | 11             | Repeat process at 0.b     |
```

Pattern 3 of strobe and ack only works if you can guarantee the sender, that after it has read the ack, the ack will be cleared before the sender sends more data. This is done with clock cycle guarantees. It may be the best way to squeeze speed out of the channel, but I'd prefer to skip it unless another approach is too slow. Basically we have to establish that the ack will not be active longer than it takes to set up the next outgoing byte of data. It must be off before the transmitter signals that the data is ready. This will fall down if the RPi gets swamped due to file sharing or compute loads. 

Pattern 4, adding in a Busy. I believe it is just like Pattern 3, but before Ack, the receiver signals busy, and ack is guaranteed to be off before Busy is off. The transmitter must then poll busy to make sure they are clear to send :). Again, Ack has to be guaranteed to be sufficiently long enough that the transmitter will catch it every time. This seems theoretically at odds with an asynchronious model, but may be sufficient in practice, at least when the TI is transmitting. I'm not as comfortable with it holding up for the RPi. 

### Sequence of events for repeating bytes from TI to RPi (sign bit control from TI, and ack + busy bits on RPi)
```
| Event | TI Data Out | TI Strobe | RPi Ack | RPi Busy | Notes                      |
|=======|=============|===========|=========|==========|============================|
| 0.a   | xx          | 0         | 0       | 0        | Start in RPi ready state   |
| 0.b   | xx          | 0         | 0       | 0        | RPi polling Syn            |
| 0.c   | xx          | 0         | 0       | 0        | TI polls for ~Busy         |
| 1     | 55          | 0         | 0       | 0        | TI stages data             |
| 2.a   | 55          | 1         | 0       | 0        | TI strobes data ready      |
| 2.a   | 55          | 1         | 0       | 0        | TI polls for ack           |
| 3     | 55          | 1         | 0       | 1        | RPi asserts Busy           |
| 4     | 55          | 1         | 1       | 1        | RPi acks                   |
| 5     | 55          | 1         | 1       | 1        | TI must notice ack         |
| 6     | 55          | 0         | 0       | 1        | RPi must notice Strobe off |
| 7     | 55          | 0         | 0       | 0        | RPi clears busy            |
| 8     | 55          | 0         | 0       | 0        | Repeat process at 0.b      |
```

The above falls down unless you can use edge detection, but we cannot reliably do that. 

## Symmetric protocol (or not)

The theory we had is that we don't want to have to engage the TI interrupt receiver to process incoming data. We should be able to let it back up on the RPi. A TI is otherwise forced to deal with data loss anyway as seen in our serial communication programs at high bit rates. 

We want the TI to be able to be as slow at receiving as it wants... You should be able to write clients in TI BASIC, and not have issues with missing bytes. 
e
The raspberry pi may also be extremely busy at times.. so it needs to be able to read data extremely slowly as well. This suggests we should be able to employ a symmetric model. 

The sequence presented in Pattern 2 should work in either direction. *However*, we want the drive to come from the TI. So receiving data should be different.

*This is untested theory*

Simplified send protocol (TI-99/4A perspective):

* write data
* write syn-counter
* poll(read) for matching ack-counter

Simplified read protocol (TI-99/4A perspective):

* write syn-counter
* poll for matching ack-counter
* read data

## C Code

Assuming we have addresses for the hardware IO ports defined as such:

```C
#define TI_DATA *((volatile unsigned char*)0x5fff)
#define TI_CONTROL *((volatile unsigned char*)0x5ffd)
#define RPI_DATA *((volatile unsigned char*)0x5ffb)
#define RPI_CONTROL *((volatile unsigned char*)0x5ff9
#define ACK_MASK 0x03
#define SEND_BYTE_REQUEST 0x02
#define RESET_REQUEST 0x01
#define READ_BYTE_REQUEST 0x06
```

### Writing a byte:
A sequence of write byte requests may begin if the counter next_syn is known, or we are starting from a state where syn is not a write byte request, such as a reset request. Sending multiple bytes just needs to increment and roll the LSB of SYN before each request. Note, we write the data before initiating the handshake.

```C
unsigned char next_syn = SYN_RESET;
...
next_syn = (next_syn + 1) & ACK_MASK | SEND_BYTE_REQUEST; // increment the counter, with role over. 
TI_DATA = 0x55; // send whatever byte we want
TI_CONTROL = next_syn; // notify the byte is ready
while ( (RPI_CONTROL & ACK_MASK) != next_syn ) {
  // wait for acknowledgment
}
```

### Reading a byte:
Requesting the PI to send a byte works the same as writing, except we read data after the handshake. And we use a request code of 0x06. The RPI only gets to use 2 bits for a response, so we mask off the high bits for the expected request.
```C
unsigned char next_syn = RESET_REQUEST;
...
next_syn = (next_syn + 1) & ACK_MASK | READ_BYTE_REQUEST;
TI_CONTROL = next_syn; // notify for a byte request
while ( (RPI_CONTROL & ACK_MASK) != (next_syn & ACK_MASK) ) {
  // wait for acknowledgement
}
unsigned char data = RPI_DATA;
```

### Reset Request:
We use a well known request value of 0x01. The ack is exactly the same as the request. So no computation is necessary. We still mask the ACK to the least significant 2 bits, as the use of the remaining 2 bits is undefined. Bit 3 is probably going to be reserved for interrupt. 
```C
unsigned char next_syn = RESET_REQUEST;
TI_CONTROL = RESET_REQUEST;
while( (RPI_CONTROL & ACK_MASK) != RESET_REQUEST ) {
  // wait for reset ack
}