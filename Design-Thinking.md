Most of the work will be done in frontend plugins.

The core (IRC client mostly) will generate events that get dumped onto the websocket. The frontend picks those events up and distributes it out to the plugins which will have listeners for whatever events they care about. Plugins do "something" and may also push events out to the queue.

Configuration will be done via a web interface. Settings will be stored in a main sqlite db for the user, each plugin can opt to have their own sqlite db as well for their own settings. That's kind of the Chrome/Firefox extension model.