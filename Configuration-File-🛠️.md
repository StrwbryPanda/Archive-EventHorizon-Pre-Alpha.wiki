# CONFIG.YML FILE
The config.yml file for the EventHorizon plugin allows detailed customization of gameplay events and tournament timing. Each section provides control over different aspects of the plugin’s behavior.

## Tournament Configuration 
This section defines the global tournament timer value.
- **tournament-timer**
  - Sets the default length (in seconds) for each tournament.
  - Example: 3600 represents a 1-hour tournament.

## Event Frequency Configuration 
Controls how frequently events occur and their type weighting.
- **event.frequency**
  - Determines the relative time between events. A higher value means events will occur less frequently.

* **event.posWeight, negWeight, neutralWeight**
  - These weights control how likely each category of event (positive, negative, or neutral) is to occur.
  - The values are relative and do not need to sum to a specific total.

## Enabled Events Configuration
This section lists all possible in-game events that can occur during a tournament.
- Each event can be enabled by including its name in the list.
- To disable an event, simply comment it out with a #.
- Events are tagged by type for clarity:
  - Attributes: Indicate if the event has positive, neutral, or negative impact on gameplay.
  - **Effects:** Apply potion-like or gameplay-altering effects.
  - **InventoryAdjustment:** Modify player inventories.
  - **BlockModification:** Modify the environment or terrain.
  - **ItemSpawn:** Spawn items around the map.
  - **MobSpawn:** Spawn mobs to interact with or challenge players.