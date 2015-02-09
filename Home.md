RLOGS Braindump

* [[Relay API]]
* [[Protocol]]

### User Experience:
_**Lobby**_
* User navigates to website and sees Lobby
* User logs into RLOGS server via web browser
* User settings are loaded (preferences, account info, stats?)
* User can view list of all current games being played on the server (show stats from in-game)

_**Play**_
* User selects a game to play
* User can edit config/rc file for selected game (config/rc file exists on RLOGS server and accessible via web)
* User loads game and plays graphical version in browser via keyboard (must have) and mouse (meh, I guess)
* User can play game as Tiles or Ascii.
* User can save game and return to RLOGS main lobby

_**Watching**_
* User can select a game to watch
* User watches game playing in browser
* User can watch game as Tiles or Ascii.
* User can access any information that the player has access to (menus, inventory, maps, etc)
* User can chat with the player or other watchers in the game
* User can exit game watching

_**Hybrid Play/Watch**_
* Player can give a watcher temporary access to control the game (become Player-Watcher)
* Player sets Player-Watcher's privilege level
** 0 = Watch Only
** 1 = Play-Watch (can't allow anyone else to Play-Watch)
** 2 = Player (can set Play-Watch levels for other Watchers)
* Player can take control back at any time

_**SimulPlay Mode**_
* Player can set SimulPlay mode, aka Twitch Plays Roguelike
* SimulPlay mode means all watchers can submit commands to control the game
* Player can turn off SimulPlay and revert back to Player-Only or give another watcher Play-Watch

_**Archive Games**_
* User can go to Archives section of lobby
* User can search for a game in the archives (similar to !lg or !lm sequell commands)
* User can load up the archived game and watch it play
* User can either starting at specified milestone or from beginning
* User can watch game as Tiles or Ascii.
* User can fast-forward, slow-down, pause, etc the action.
* User can enter game at specified location as a Player (creates a new game for that Player on server)
* User can exit archive game watching
* User can watch another person who has loaded up an archive game and chat in that game

_**SSH**_
* User logs into RLOGS server via ssh
* Same requirements as above, except there's only an Ascii
** This may not be a firm requirement if we can display Tiles AND Ascii above for the web version

### Game Developer

_**Dev Stuff**_
* Dev creates game that has Ascii and Tiles display modes
* Dev creates Draw functions that can send graphics to RLOGS (canvases?)
* Dev exports milestone file in specified format with in-game highlights (per game version)
* Dev exports logfile file in specified format with post-game stats summary (per game version)
* Dev exports score file in specified format with post-game score summary (per game version)
* Dev exports breadcrumbs/replay/ttyrec file/data to aid in game watching and archives (per user or game version?)
* Dev exports "morgue" file, summarizing the entire game history to date. New file per game. (per user)
* Dev compiles version of game in whatever language they want and puts it on the server

### Backend/Misc

_**???**_

* Might be nice to build in a server bot that can compile all of the exported data
* Might be nice to have a server bot announce pertinent milestones/logs/scores in IRC
