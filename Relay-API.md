# RLOGS Relay API (Second draft)

## Overview

RLOGS, or at least this part, is intended to synchronize display state between a game server (the game itself) to a game client (the player on a web browser or console app).  To facilitate this, the RLOGS Relay server serves as an intermediary between the two.  Display events are passed, mostly intact, from the game to all viewing clients.

## Components

These are the proposed components, from game to user:

* Game: The game app.  This is either the actual game using an API to communicate with Relay, or a "TTY reader" app that accomplishes effectively the same thing.
* Relay: Accepts display state from Game, then relays it to one or more Clients.
* Client: The user-side display application.

Other components may be added for authentication etc.

## Protocol

Needs research.  Relay -> Client is JSON compressed with zlib.  Game -> Relay could be a raw TCP or Unix socket, since these are presumably on the same system.

## Message format

This is the basic structure for an RLOGS message:
```
{
  msg_type: string,
  msg_data: object
  [ extra fields as necessary? ]
}
```

## Data types:

### `tiledef`

Defines a particular tile.

```
{
  id: int,
  (char): string(1),
  (fg_color): '#964B00' : color,
  (sprite): ['jackal', 'blood'] : array<string>,
  (opacity): 255 : int,
  (bg_color): '#000000' : color
}
```

`char`: The character to show in TTY mode.  If not defined, tile will be blank in TTY mode.  UTF-8 string (only first character is displayed).

`sprite`: URIs to sprite graphics.  Displayed bottom-first (last item on top).

## Message types, server -> client:

### `tiledefs` : array<tiledef>

Defines `tiledef` objects.

### `viewdef`

Creates a viewdef (viewport definition).  Normally these are set up when the client first connects.

```
{
  id: int,
  w_min: int,
  h_min: int,
  (w_max): int,
  (h_max): int,
  (bg_color): color
}
```
`w_min` and `h_min` are required.  Viewports will be drawn in order (low `id` on bottom).

LIMITATION: `w_max` and `h_max` will not be initially implemented.  Viewport size will be fixed.

TODO: See how other windowing/tty libraries handle scalable viewports.

### `draw`

Draws tiles.  All tiles drawn _should_ have been defined with `tiledef`.

```
{
  viewport: int (0),
  x: int (0),
  y: int (0),
  (w): int (viewdef's w_min),
  (h): int (viewdef's h_min),
  tiles: array<tiledef>
}
```

`tiles`: Ttiles in this area, from top-left to bottom-right.

Each tile can be defined as any of the following:

* `tiledef` objects, or an array of such
* Ints representing tiledef IDs, or an array of such

Arrays represent multiple (transparent) graphics on the same tile.  They are drawn in order, i.e. back-to-front.

One of the jobs of the Relay app is to hash literal tiledefs and convert them to the appropriate tiledef ID, to optimize bandwidth.  This also simplifies the API on the Game end -- the Game can simply send literal tiledefs for each tile without bothering to track IDs, since bandwidth is not a real concern there.

LIMITATION: For initial implementation, viewport is cleared with each draw.  Should views be modifiable?

TODO: Should scrolling be implemented?

## Message types, client -> server:

### `req_tiledef` : array<int>

Requests tiledefs from the server.  Ideally the server should have anticipated this ahead of time but this mechanism should exist for lazy loading or to allow the client to clear rarely-used tiledefs from cache as necessary.

### `input_kb` : int

The keycode for a key pressed.  Should take priority over other messages to minimize latency.

## TODO

* Configuration option somewhere for base URI of tile graphics.  Use full URL for now.
* Tiledef sizing etc.
* Everything else!
