Outdated in [9605e37](https://github.com/phgm-d3ab/nmp/commit/9605e37eecc8332de1ec8964fd29d9072027ee25)

This system manages encapsulated payload. Each packet can consist of up to 32 different messages, each message has its own 4-byte header. Payload is zero padded so that it's total length is a multiple of 16.

#### Message
Every message inside a payload has a header which is a two unsigned 16-bit integers representing sequence number, flags and length:
```C
struct message
{
   u16 seq;
   u16 len;
};
```
Sequence numbers start at zero for new connections and increment monotonically with every message. Once the maximum `u16` value is reached, sequence number 'wraps around' as any other unsigned integer.
Length field contains byte length of a message plus a couple of top bits for flags. These flags include:

* 15th bit marks 'no acknowledgement' message
* 14th bit is reserved for the future

#### No acknowledgement message
Regular messages marked with no acknowledgement flag are considered 'noack' messages. These messages are basically like 'encrypted UDP', they are neither ordered nor reliable. In essence, no acknowledgement messages provide out-of-band functionality within current session. 

Note: the one nice property they have is this: because of counter (nonce) validation there will be no duplicates.

#### Acknowledgment
ACK consists of sequence number that represents most recent received message plus a mask that indicates status of last 32 messages. The good way to think of this is ACK sets a starting point and mask maps status of a number of messages since that starting point: 1 received, 0 not received.

Here is 4 bit example:

```
+-----+---+---+---+
|ack 4|   |   |   |
+-----+---+---+---+
|  1  | 1 | 0 | 1 |
+-----+---+---+---+
```

Explanation: the latest received message has sequence number 4, numbers 3 and 1 have also been received but number 2 was not.

ACK itself is defined as follows:
```C
struct
{
	u16 ack;
	u16 pad1;
	u32 mask;
	u64 pad2;
};
```
Note members `pad1` and `pad2` are there to account for structure padding and to make acknowledgement be 16 bytes in size.

#### Making the payload
There is no strict order in which messages are put into payload, although it makes sense to arrange them in the order of their creation:

```
[msg1][msg2]...[msgN]
[      payload      ]
```

Current implementation also tries to fit as much data into payload as possible: lets say messages 1 and 2 have been sent, if at the time of making the payload that contains message 3, ACKs for 1 and 2 have not been received, the next payload will contain messages 3, 1 and 2 (given that they fit into size limitations). So when making a payload, nmp will put fresh messages first (in the order they were queued), then try and include anything that has not been acked yet (starting from the oldest).

In the end, the entire payload is padded with zeros so it's size is a multiple of 16. In this form it is forwarded to encryption layer and then sent over network.