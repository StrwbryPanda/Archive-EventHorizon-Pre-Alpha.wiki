# Potential Issues & Compatibility Problems ⚠️ 
While EventHorizon is designed to work smoothly with most Paper-based Minecraft servers, there are a few potential issues and compatibility concerns to keep in mind:

## 🔄 Command Conflicts
Other plugins that register similar commands (e.g., /event, /start, etc.) may conflict with EventHorizon.
Use fully-qualified command paths like /eventhorizon to avoid conflicts.

## 🧱 Minecraft Version Support
The plugin is optimized for the latest stable Paper builds.

Compatibility with older or highly customized server builds may vary.

## 🧪 Spectator Mode Behavior
Some events may incorrectly affect players in spectator mode. This is a known issue and under review.

## 🧠 Event Weight Logic Bugs
Minor bugs may occur when modifying event.posWeight, negWeight, or neutralWeight. Be cautious when customizing.

## 🐛 Event Triggers While Paused
Events may still trigger even when the tournament is paused or stopped. Ensure you're using /eventhorizon pause or /eventhorizon end properly.

## 📦 Plugin Interference
Plugins that manipulate world state (e.g., WorldEdit, WorldGuard) or entity behavior (e.g., MythicMobs) might interfere with EventHorizon’s mob and block events.

Test carefully in conjunction with those plugins before going live.

## 💾 Scoreboard Glitches
Occasionally, scoreboards may show incorrect values (e.g., red 0s). These are mostly cosmetic but can be distracting.