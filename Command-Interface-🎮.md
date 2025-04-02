# How to Use EventHorizon Commands in Minecraft
To interact with the EventHorizon plugin, all commands must start with /eventhorizon. The primary interface for user interaction will be chat commands, built using the Paper API command framework. This framework will be used to design and implement all core commands for the EventHorizon plugin, allowing users to control and interact with tournaments directly through the in-game chat.

## Admin Commands
- **/eventhorizon begin**
  - Command "begin" will start the tournament
* **/eventhorizon end**
  - Command "ends" will concluded the tournament.
+ **/eventhorizon pause**
  - Command "pause" will pause the tournament.
- **/eventhorizon resume**
  - Command "resume" will continue the tournament.
* **/eventhorizon trigger [eventName]**
  - Command "trigger" manually prompt an event by name.

## User Commands 
- **/eventhorizon help**
  - Command "help" will display helpful information and available commands to the user.

