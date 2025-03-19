Packet Information
==================
Client and server talk to one another via exchange of packets over TCP.  All packets take the form of 2 bytes length (little-endian short int), 4-bytes ASCII "id" (tag, etc), and then a variable sized payload.  Packets from the client to the server all have an id beginning with "DS" (capital letters), whereas server responses begin with "ds" (lowercase).

Compression
-----------
Packet transfers in either direction may be compressed by a form of [Run-Length Encoding](https://en.wikipedia.org/wiki/Run-length_encoding) to save bandwidth.  Compressed packets have the high bit of their length set, whereas uncompressed do not - hence, the maximum size of a packet is 0x7fff bytes.

The compression only reduces sequences of 2 or more 0x00 values.  Runs of other values are not compressed.  Because most packets have a considerable number of 0-bytes, this saves space while being easy to (de)code.

An example of the compression routines is available in [compression.py](https://github.com/greg-kennedy/DarkSunOnline/blob/main/DSOServer/compression.py), with usage in the corresponding `tests/` folder.

Client Packets
--------------
A list of packets sent from the client follows.

Server Packets
--------------
A table of packets sent from the server to the client follows.

"PZSTR" in Format column means "uint32[length], NUL-terminated string [length]", i.e. Pascal + C-string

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
| dsDT |  |
| dsGL |  |
| dsHS |  |
| dsMC |  |
| dsMN |  |
| dsNM |  |
| dsNO |  |
| dsNR |  |
| dsOE |  |
| dsOW |  |
| dsPS |  |
| dsRD |  |
| dsRG |  |
| dsRI |  |
| dsRL |  |
| dsRS |  |
| dsSL |  |
| dsSM |  |
| dsSR |  |
| dsWE |  |
| dsWT |  |
