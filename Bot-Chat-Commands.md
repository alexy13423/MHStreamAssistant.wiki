So you've got a handy bot that gives you control over a queue, and who you're playing with. But how exactly do your viewers interact with the bot?

Well, it's a bot, so through chat commands, obviously!

# Chat Commands

* !hire: This adds people to the queue. The proper notation for this is !hire (name) (HR), so it would be invoked by saying something like "!hire Popoto 80". **The HR number is used to identify the category of HR the viewer is for the sake of the Hire HR Break/HR/LR buttons in the Hunter List panel, so ideally, this number should at least be above 8 if a viewer is HR Break, and accurate otherwise.**

* !skip: This puts the skipped status on a viewer, unless they're unable to be currently skipped (because they're either already playing, have played, or are currently skipped). Viewers should use this so that the streamer knows that they currently can't play, and therefore don't waste time being waited on when they're not there.

* !unskip: This moves the viewer out of skipped status, and back into their waiting status.

* !upnext: This shows the next three viewers that the Hire Next button will pull out. **This is a temporary command, until a !list command can be implemented in full again!**

* !list: _While not currently implemented yet, this command is intended to allow viewers to see the full list on an external source somewhere, probably Google Sheets. This is a planned feature._