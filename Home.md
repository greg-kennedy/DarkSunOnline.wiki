# Dark Sun Online reverse engineering notes
[Dark Sun Online: Crimson Sands](https://en.wikipedia.org/wiki/Dark_Sun_Online:_Crimson_Sands) was an early MMORPG released in 1996.  The game was published by Total Entertainment Network ("TEN"), which had a front-end application / launcher for login + dialup access.  The game supported a large number of players online at once, received a number of updates, but shut down permanently with dissolution of TEN in around 2000.

## TEN Lobby
TEN Lobby (or Frontend, "TENFE", etc) is the front-end entry point for all games on the TEN system.  It offered dialup access, a login page, etc. and would provide networking for systems e.g. TCP/IP etc.  Part of the system was a matchmaking service or server-browser like Gamespy.  So, for a game like Quake, you could log in to TEN and then create a server and it'd show up in the TEN lobby server browser for others to join... or, you could log in and join an existing server.

For DSO, TEN themselves would host the game server(s) on their network.  There would be only a handful (similar to e.g. UO shards or whatever) and players did not run their own servers.  The boot process for DSO works like this:

* User logs into TEN Lobby
* User picks DSO and chooses the server they want to play on
* TEN Lobby writes a special file to the DSO folder called `tenaddr.ini` with host, port, and "token" (TEN user login credentials) for the DSO client to pick up and make a connection
* TEN Lobby launches DSO.

(If you delete `tenaddr.ini` and launch DSO manually, you get a message box that says "you must launch the game via the lobby" instead)

Once this file is written and game is launched, TEN Lobby's role is finished.  DSO Client picks up from here by reading the file and attempting a connection.  See below...

## DSO Host
The DSO Host is the singular Dark Sun Online server which players would connect to.  Info on this piece is scarce but a few quotes from some sources help to illuminate what's happening internally:

> There was a project to reproduce the server 20 years ago that ended up floundering with no progress made, in part due to the server producing binary chunks of client state that had to be loaded for the game to initiialize. Interestingly the game was actually peer to peer once running, only the initial client authentication and player state were stored on the server, and players were then notified of each other's addresses with the first player in a region becoming the host for that area.

[https://www.myabandonware.com/game/ad-d-dark-sun-online-crimson-sands-ark](https://www.myabandonware.com/game/ad-d-dark-sun-online-crimson-sands-ark)

> ...These problems came as a result of taking a stand-alone game and turning it into a multiplayer game with a peer-to-peer networking system. Game logic then ran locally on the client, rather than on the host. Rich Donnelly has a little more insight on this, and explains it thusly: "The game environment itself, having been converted from a stand-alone product to an online product, left the game with most of the logic running on the user side. The host itself merely transfers the information back and forth between all the players, keeping everyone in a huge loop of data sets. This causes some serious problems with hacking, as people could use editors on their local machines and change critical data.

[https://web.archive.org/web/20210923151200/http://www.gamasutra.com/view/feature/3235/](https://web.archive.org/web/20210923151200/http://www.gamasutra.com/view/feature/3235/)

Some sites erroneously state that the game is "peer to peer", which is possibly true (investigation pending) but not in the sense that we usually think of a "peer to peer" game today.  The DSO server takes a more active role here, being the central coordination point for player login / character save+load / transfer between regions.  Much of the game logic itself seems to run client-side (e.g. players moving their inventory items around, opening chests, battling, etc) rather than a modernized MMO in which all logic is on the server.  This should make it easier to build a replacement, but it is unfortunately not as straightforward as _just_ a matchmaking server.

## DSO Client
There are multiple versions of the DSO client.  A version 1.0 release was apparently produced on CD and sold at retail; this version includes an opening video cutscene that was not available in subsequent (online) releases.  Other (later) versions were distributed by TEN.

The game underwent some development during its lifespan, as MMOs do, with at least these version releases.  New versions were packaged as `DSOZIP.EXE`.  It would be nice to collect as many of these as possible, to have a more complete game release history.  The version at [https://www.myabandonware.com/game/ad-d-dark-sun-online-crimson-sands-ark](https://www.myabandonware.com/game/ad-d-dark-sun-online-crimson-sands-ark) seems to be a .zip of someone's DSO installation at the time.

List of known versions:
* [Version 1.0](Version-1.0)
  * CD with Redbook audio: [https://archive.org/details/DSOV1_0](https://archive.org/details/DSOV1_0)
  * TEN CD with installer: [https://archive.org/details/Total_Entertainment_Network_Play_the_Planet_USA](https://archive.org/details/Total_Entertainment_Network_Play_the_Planet_USA)
  * Loose files: [https://archive.org/details/add-dark-sun-online-crimson-sands-win-en](https://archive.org/details/add-dark-sun-online-crimson-sands-win-en)
* Version 1.5
* Version 1.6
* Version 1.7 (1997-09-05)
* Version 1.8 (1997-10-10)
* Version 2.0 (1997-12-18)
  * Info only: [https://web.archive.org/web/19980115084659fw_/http://www.ten.net/games/darksunonline/files.html](https://web.archive.org/web/19980115084659fw_/http://www.ten.net/games/darksunonline/files.html)
* Version 2.5 (1998-07-17)
  * Info only: [https://web.archive.org/web/19990202142529/http://www.ten.net/aboutten/pressreleases/980717a.html](https://web.archive.org/web/19990202142529/http://www.ten.net/aboutten/pressreleases/980717a.html)
* Version 2.6 (1998-08-17)
* Version 2.7
  * Info only: [https://web.archive.org/web/19990223211020/http://www.ten.net:80/games/darksunonline/files.html](https://web.archive.org/web/19990223211020/http://www.ten.net:80/games/darksunonline/files.html)

DSO Client is a Win16 application - it will even run under Windows 3.11 - but requires `WINSOCK.DLL` which was not commonly provided until Windows 95.  On launch, it loads the `tenaddr.ini` file and tries to connect to the ip / port combination listed, with a message like this:
```
\x14\x00DSIT\n\x00\x00\x00553793965\x00
```

which contains (at least):
*  2 bytes Message Length (20 bytes)
* "DSIT\n" action (Dark Sun IniT maybe?)
* "553793965" (user token, from `tenaddr.ini`)

At this point it expects the server to respond with appropriate message (login accepted, here's the character list, whatever).  **This portion requires a lot of debugging / reverse-engineering to determine expected server responses**.  Debugging Win16 applications is difficult as many Windows tools are 32-bit only (OllyDbg), and while you can attach to NTVDM it is an extra layer of abstraction which makes debugging tedious.

**[More details on getting reverse-engineering tools working on the client.](Client-Disassembly)**

Connection logs are written to `connect.txt` which may help in diagnosing issues.

## Official Documentation
From https://mocagh.org/loadpage.php?getgame=darksunonline:
- Manual PDF: https://mocagh.org/ssi/darksunonline-manual.pdf
- Data Card PDF: https://mocagh.org/ssi/darksunonline-refcard.pdf