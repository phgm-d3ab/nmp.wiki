### Disclaimer
This entire section is experimental and is subject to change. The handshake described here is likely to be replaced completely by something widely used and tested. The only exception to these statements is ChaCha20-Poly1305 authenticated encryption, it is probably here to stay.

### Overview
Each new connection starts with a handshake. This handshake allows to set up two encryption keys that each party uses for transport layer encryption. Initiator sends a request, receiver of this request authenticates it and sends a response. Initiator then authenticates this response and sends either an empty data packet or fresh messages right away should there be anything in queue already. 

### Definitions
- `aead_encrypt(key, aad, plaintext)` ChaCha20-Poly1305 AEAD encrypt operation as defined in RFC 8439
- `aead_decrypt(key, aad, ciphertext, tag)` reverse operation
- `hash(data)` BLAKE2s
- `hash_keyed(key, data)` BLAKE2s with a key
- `dh(secret, public)` curve25519 DH operation
- `pubkey(secret)` curve25519 operation used to compute public key from a secret
- `timestamp()` 64 bit unsigned integer that represents milliseconds of international atomic clock


### Handshake
The idea of this handshake is simple: using cryptographic primitives each party computes a shared state, authenticating each other in the process and then computes two encryption keys. This process is split into state1 and state2. The first state is a 'halfway' point, at this stage we can confirm initiator's identity and ask application to allow this connection. If application accepts this public key, we can proceed: upgrade to state2, generate response and compute encryption keys. When initiator receives a response, it is authenticated and initiator reaches state2.

Each handshake sequence involves a static key and an ephemeral key from each party, so four different keys are at play and four DH operations are performed. None of the secrets are allowed over network, only public keys and hashes. No public key is ever used twice.

#### Initiator
The initiator packet consists of header, ephemeral public key, encrypted payload and a Poly1305 tag. Inside the encrypted payload there is a static public key of initiator, timestamp and a hash of state1.
Current implementation defines initiator packet as follows:

```C
struct initiator
{
    struct
    {
        u8 type;
        u8 pad[3];
        u32 session_id;
        u64 counter;
        u8 ephemeral[32];

    } header;

    struct
    {
        u64 timestamp;
        u8 key_static[32];
        u8 hash[32];

    } encrypted;

    u8 mac[16];
};
```

Following is the procedure to generate this packet:

```
temp_key = hash(dh(ephemeral, remote_static))
state1 = hash_keyed(temp_key, dh(static, remote_static))

aad = header | pubkey(ephemeral)
plaintext = timestamp() | pubkey(static) | hash(state1)

initiator = aead_encrypt(temp_key, aad, plaintext)
```
First, we have to generate an ephemeral key. Using this ephemeral the first DH operation is performed to compute temporary key: `hash(dh(ephemeral, remote_static))`, this means that only the owner of specified public key can correctly decipher this packet. Then state1 is calculated using keyed hash: result of 'static-to-static' DH operation is hashed using this temporary key. This allows receiver to authenticate initiator as this hash can only be computed correctly by an owner of provided static key, plus the key used for hashing this depends on freshly generated ephemeral from initiator's side so state1 is never a constant. Timestamp, initiator's static key and hash of state1 are put into payload, which is then encrypted using AEAD. 

Storing the ephemeral key and state1 allows to rebuild initiators with session id preserved and timestamp updated. 

#### Responder 
Receiver of initiator packet takes a following course of actions:

1) Read and authenticate initiator packet
2) Ask application for permission to accept static key specified inside initiator packet
3) Generate response
4) Compute encryption keys

So basically, given that verification checks out and application accepts requested public key, responder is able to perform entire handshake sequence right away.

Lets start with the encrypted payload:
```
temp_key = hash(dh(static, remote_ephemeral))
paintext = aead_decrypt(temp_key, header | remote_ephemeral, ciphertext, tag)
```

Receiver does the first DH: static against remote ephemeral, hash of this DH is the key. If key is not correct, content of initiator packet is not revealed. 

```
(timestamp, remote_static, hash) = plaintext
state1 = hash_keyed(temp_key, dh(static, remote_static))
local_hash = hash(state1)
```

At this stage receiver verifies that this packet is not expired by using included timestamp, computes state1 and is able to compare local state1 hash to received one. If these checks complete it means receiver got a valid request: static key is authenticated, packet is recent. It is time to ask application layer to accept this public key.

If application accepts this request, receiver is allowed to proceed: generate an ephemeral key, compute state2.
```
state2 = hash_keyed(state1, dh(ephemeral, remote_static))
```
Now its time generate a response, ephemeral key and state2 are needed to perform this operation. Current definition of responder packet:

```C
struct responder
{
    struct
    {
        u8 type;
        u8 pad[3];
        u32 session_id;
        u8 ephemeral[32];

    } header;

    u8 hash[32];
};
```

The procedure for this packet is simple: just hash the header using state2 as a key. This ensures that only a valid receiver could generate this hash, which authenticates responder.

```
header_data = header | pubkey(ephemeral)
responder = header_data | hash_keyed(state2, header_data)
```  

The last step is computing keys for the session.

So far there were three DH operations: initiator's ephemeral key against responder's static, initiator's static against responder's static and responder's ephemeral against initiator's static key. Now its time to do the last one: ephemeral against ephemeral. Hashing result of this DH gives us responder's key, hashing this key again gives us initiator's key:

```
responder_key = hash_keyed(state2, dh(ephemeral, remote_ephemeral))
initiator_key = hash_keyed(state2, responders_key)
```

### Initiator: processing response
Header of a response has an ephemeral key which is what initiator wants to compute state2:

```
(header, remote_ephemeral, hash) = responder
state2 = hash_keyed(state1, dh(static, remote_ephemeral))
local_hash = hash_keyed(state2, header | remote_ephemeral)
```
If computed hash matches the hash inside a response packet, initiator can proceed and generate the keys.

### Transport layer encryption
Once the handshake is completed, session has two separate keys for both parties. Each party uses only one key for `aead_encrypt()` operation. The need for two keys comes from using UDP: it would be quite a major task to track nonces if there was just a single key. Using one key for encryption only allows to conform to ChaCha20's requirement for unique nonces and since RFC 8439 (7539) allows 96 bit nonce to take a form of 32 bit constant plus a 64 bit counter, solving this problem becomes trivial: just increment a counter on each encrypt operation.

Encryption and decryption of all transport layer payloads are done exactly the same:
```
(header, ciphertext, tag) = aead_encrypt(send_key, header, payload)
packet = (header, ciphertext, tag)
```

Decryption:
```
(header, ciphertext, tag) = packet
plaintext = aead_decrypt(receive_key, header, ciphertext, tag)
```
If tags do not match, packet is discarded.