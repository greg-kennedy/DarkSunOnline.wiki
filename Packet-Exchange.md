# Packet Information
## Basic Format
Client and server talk to one another via exchange of packets over TCP.  All packets take the form of 2 bytes length (little-endian short int), 4-bytes ASCII "id" (tag, etc), and then a variable sized payload.  Packets from the client to the server all have an id beginning with "DS" (capital letters), whereas server responses begin with "ds" (lowercase).

Many data fields appear to be 32 bits long (i.e. uint32 aka DWORD).

Many strings are encoded as "uint32[length], NUL-terminated string [length]", i.e. Pascal + C-string. In the Format column of the tables below, these will be referred to via the shorthand "PZSTR". Note that `length` includes the null terminator.

## Compression
Packet transfers in either direction may be compressed by a form of [Run-Length Encoding](https://en.wikipedia.org/wiki/Run-length_encoding) to save bandwidth.  Compressed packets have the high bit of their length set, whereas uncompressed do not - hence, the maximum size of a packet is 0x7fff bytes.

The compression only reduces sequences of 2 or more 0x00 values.  Runs of other values are not compressed.  Because most packets have a considerable number of 0-bytes, this saves space while being easy to (de)code.

An example of the compression routines is available in [compression.py](https://github.com/greg-kennedy/DarkSunOnline/blob/main/DSOServer/compression.py), with usage in the corresponding `tests/` folder.

## Client Packets
A list of packets sent from the client follows.

| ID | Meaning | Format | Notes |
| -- | ------- | ------ | ----- |
| DSDT | Date Time? | perm_id[uint32] | Request date and time from server? (Windows 3.x didn't have Internet time sync built-in) |
| DSIT | Initialize TEN? | token[PZSTR] | Initial client packet, containing token from tenaddr.ini |
| DSNS | Name Select? | index[uint32] | TBD |
| DSPS | Position Set? | perm_id[uint32] type[uint32] x[uint32] y[uint32] reg[uint32] | TBD |
| DSRD | Read Memory Block | perm_id[uint32] block[fourCC] datatype[uint32] key[uint32] addr[uint32] len[uint32] | Reads a block from shared memory |
| DSRS | Read Seed? | perm_id[uint32] index[uint32] | Request random number generator seed with given index? |
| DSSL | Send Live? | _[no data]_ | Appears to be a keep-alive/heartbeat packet |
| DSWT | Write Memory Block | perm_id[uint32] block[fourCC] _[additional data]_ | Writes a block of data to shared memory |

## Server Packets
A table of packets sent from the server to the client follows.

| ID | Meaning | Format | Notes |
| -- | ------- | ------ | ----- |
| dsIN | Initialization | perm_id[uint32], 4 x permissions[uint8], sel_name[PZSTR], 4 x (unknown[uint32], name[PZSTR]), process_id[uint32] | `perm_id` is assigned to a client for a session, used in many other packets |
| dsNI | No Init | | Sent during init when user is already logged in, rather than dsIN |
| *dsNI | Not Implemented | | No effect when sent after successful dsIN login |
| dsCL | Close | perm_id[uint32] | Closes a connection (forces client exit), if `perm_id` matches the client's ID |
| dsCM |  |
| dsCX |  |
| dsDI |  |
| dsDP |  |
| dsDT | Date / time | seconds[uint32] days[uint32] | Sets client date (epoch unknown) from the host in response to `DSDT` request |
| dsGL |  |
| dsHS | Host Message | message[PZSTR] | Display "Broadcast from host: [message]" in client chat |
| dsMC |  |
| dsMN |  |
| dsNM |  |
| dsNO |  |
| dsNR |  |
| dsOE |  |
| dsOW |  |
| dsPS | Set Position | perm_id[uint32], count[uint32], count x (unknown[uint32], x[uint32], y[uint32], region[uint32]) | Send a list of updated player positions. |
| dsRD | Read Memory Block | [varies] | Reads a block from shared memory.  Response depends on the block "type". |
| dsRG |  |
| dsRI |  |
| dsRL | Roll Dice | perm_id[uint32], slot_id[uint32], new_seed[uint32] | Advance and return new RNG seed for player + slot |
| dsRS | Read Seed | perm_id[uint32], slot_id[uint32], seed[uint32] | Send RNG seed associated with this player + slot |
| dsSL | Ping Reply | tick[uint32] | Send host tick count to client.  Reply to Ping request.  Also causes client to delete connect.txt logs |
| dsSM |  |
| dsSR |  |
| dsWE | Write Error | perm_id[uint32], block[FourCC], index1[uint32], index2[uint32], key[uint32], length[uint32] | Negative ACK of attempted "broadcast write" |
| dsWT | Write Success | perm_id[uint32], block[FourCC], index1[uint32], index2[uint32], key[uint32], length[uint32] | ACK of attempted "broadcast write" |

## FourCC Codes ##
`DSRD`/`DSWT` packets appear to contain 4-byte ASCII sequences that specify a content type. Observed values follow.
| FourCC | Meaning | Format | Notes |
| ------ | ------- | ------ | ----- |
| GLOB | TBD | TBD | TBD |
| PCIN | Player Character In (region)? | TBD | TBD |
| PCOU | Player Character Out (of region)? | TBD | TBD |
| PCQK | TBD | TBD | TBD |
| PCSA | Player Character Save? | TBD | TBD |

# Sequences
Below are some observed packet exchange sequences. Note that server responses are being provided by prototype recreated server software, so which responses are sent, their ordering, and their contents are not authoritative.

## Startup
1. Client sends DSIT on connect
2. Server responds dsIN
3. Client sends DSNS, 2 DSWT (containing `PCQK` signature), DSPS, DSDT
4. Server sends dsDT
5. Client sends 4 DSRS (with different index numbers in the last DWORD), DSRD (containing `PCSA` signature)
6. Server sends dsRD (containing `PCSA` signature)
7. Client sends DSRD (containing `GLOB` signature)
8. Server sends dsRD (containing `GLOB` signature)

Steps 7 & 8 seem to repeat in order to exchange a sequence of GLOBs.