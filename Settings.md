## Layer

| Name | Description | Type | Default |
|------|-------------|------|---------|
| Layer Chance | The percentage probability of the specified type appearing in game in Classic, Custom or Killing Only Modes | Percentage | 0% |
| Layer Count | How many instances of the specified type should spawn in Custom Mode, for certain layers it's the number of pairs | Number | 1 |
| Layer Is Unique | Dictates whether only one of the specified type should spawn in All Any/Role Lists | Toggle | Off |
| Layer Is Active | Dictates whether or not the specified type spawns in All Any Mode (since percentages are not a thing there) | Toggle | Off |
| Ability Cooldown | The cooldown on the ability's button, if any | Time | 25s |
| Ability Duration | How long does the ability last for | Time | 10s |
| Ability Delay | How much time must pass for the ability to trigger | Time | 5s |
| Max Ability Uses | How many times can the ability be used if there's a limit on it | Number | 5 |
| Layer Can Vent | Dictates whether the specified type can vent | Toggle | On |
| ┗ Layer Can Switch Vents | Dictates whether the specified type can change vents to move around, or else they can only use vents to hide | Toggle | Off |

***Keep in mind not all layers have to have these types of settings, these settings mentioned above are the most common type of settings for all layers.***

## Alignments

| Name | Description | Type | Default |
|------|-------------|------|---------|
| Max Count | Dictates the maximum number of roles from the alignment will spawn | Number | 5 |

## Factions

| Name | Description | Type | Default |
|------|-------------|------|---------|
| Max/Min Role Count | Dictates the minimum/maximum number of roles from the faction will spawn (not a hard cap since role gen might go out of bounds) | Number | 5 |
| Faction Can Vent | Dictates whether members of this faction can vent, this is then overwritten by the specific venting settings for the roles | Toggle/String | True (Non-Crew)/Never (Crew) |
| Vision | How far can members of the faction see | Factor | 1x for Crew, 2x for Intruders and Syndicate, 1.5x for Neutrals |
| Flashlights | Dictates whether members of the faction use a flashlight or not | Toggle | False |

## Non-Role Layers

| Name | Description | Type | Default |
|------|-------------|------|---------|
| Max/Min Layer Type | Dictates the minimum/maximum number of layers of the mentioned type will spawn | Number | 5 |

## Game Settings

| Name | Description | Type | Default |
|------|-------------|------|---------|
| Player Speed | Self descriptive | Factor | 1.25x |
| Ghost Speed | Self descriptive | Factor | 3x |
| Interaction Distance | How far is too far to interact | Distance | 2m |
| Emergency Button Count | How many times can players call meetings | Number | 1 |
| Emergency Button Cooldown | Self descriptive | Time | 25s |
| Discussion Time | Self descriptive | Time | 30s |
| Voting Time | Self descriptive | Factor | 60s |
| Taskbar Updates | How does the taskbar update | String | Meeting Only |
| Confirm Ejects | Displays the roles/factions of ejected players | Toggle | False |
| ┗ Ejection Reveals Roles | Displays the roles/factions of ejected players | Toggle | False |
| Enable Game Start Cooldowns | Toggles whether the game start cooldowns are applied or not | Toggle | True |
| ┗ Game Start Cooldowns | Upon the start of the game, overrides the cooldowns of related abilities to this value | Time | 10s |
| Enable Meeting End Cooldowns | Toggles whether the meeting end cooldowns are applied or not | Toggle | True |
| ┗ Meeting End Cooldowns | Upon the end of the meeting, overrides the cooldowns of related abilities to this value | Time | 15s |
| Enable Ability Failure Cooldowns | Toggles whether the ability failure (when you couldn't use your ability) cooldowns are applied or not | Toggle | True |
| ┗ Ability Failure Cooldowns | Upon failing to use an ability, overrides the cooldowns of related abilities to this value | Time | 15s |
| Player Report Distance | how close must a player be to a body to report it | Distance | 3.5m |
| Chat Cooldown | How much should a player wait to send a message | Time | 3s |
| Chat Character Limit | How much can a player type out before they can't anymore | Number | 200 |
| Lobby Size | Self descriptive | Number | Auto-updates to whatever you set it as when making the lobby, otherwise 15 |

## Game Modifiers

| Name | Description | Type | Default |
|------|-------------|------|---------|
| Serial Venters | Decides how players vent | String | Default |
| Anonymous Voting | Voter bloops are modified to be grey or invisible during vote tallying | String | Enabled |
| No Skipping | Whether the meeting button is disabled | String | Never |
| First Kill Shield | Adds a shield that protects the first dead player from the previous round | Toggle | True |
| ┗ Who Sees First Kill Shield | Self descriptive | String | Everyone |
| Factioned Evils Know The Roles Of Their Team | Self descriptive | Toggle | True |
| Visual Tasks | Disables animations for certain tasks | Toggle | False |
| Player Names | How the game handles player names locally | String | Hide Obstructed |
| Whispering | Toggles the whispering system | Toggle | True |
| ┗ Everyone Is Alerted To Whispers | Players are told who's whispering who | Toggle | True |
| Kill Animations Show Modified Player | Toggles whether the player's changed outfit is what appears on the kill animation | Toggle | True |
| Enable Abilities | Self descriptive | Toggle | True |
| Enable Objectifiers | Self descriptive | Toggle | True |
| Enable Modifiers | Self descriptive | Toggle | True |
| Players In Vents Can Be Targeted | Self descriptive | Toggle | False |
| Cooldown Decreases Even While In A Vent | Self descriptive | Toggle | False |
| Parallel Medbay Scans | Whether players have to wait for others to scan | Toggle | False |
| Dead Can See Everything | Whether dead players are able to see every little detail about players | Toggle | False |

## Game Announcements

| Name | Description | Type | Default |
|------|-------------|------|---------|
| Enable Game Announcements | Toggles messages being sent at the start of the meeting dictating who died to who, where and other things (some message will still be sent, regardless of this setting) | Toggle | False |
| ┣ Reported Body's Location Is Announced | Self descriptive | Toggle | False |
| ┣ Every Body's Role/Faction Is Announced | Self descriptive | String | Never |
| ┗ Every Body's Killer's Role/Faction Is Announced | Self descriptive | String | Never |

## Map Settings

| Name | Description | Type | Default |
|------|-------------|------|---------|
| Map | Selects the next map | String | Whatever you set it to in the pre-lobby menu, otherwise Skeld |
| ┣ Skeld Chance | The percentage probability of the Skeld map being chosen | Percentage | 0% |
| ┣ Mira HQ Chance | The percentage probability of the Mira HQ map being chosen | Percentage | 0% |
| ┣ Polus Chance | The percentage probability of the Polus map being chosen | Percentage | 0% |
| ┣ dlekS Chance | The percentage probability of the dlekS map being chosen | Percentage | 0% |
| ┣ Airship Chance | The percentage probability of the Airship map being chosen | Percentage | 0% |
| ┣ Fungle Chance | The percentage probability of the Fungle map being chosen | Percentage | 0% |
| ┣ Submerged Chance | The percentage probability of the Submerged map being chosen with the mod active | Percentage | 0% |
| ┗ LevelImpostor Chance | The percentage probability of a Level Impostor map being chosen with the mod active | Percentage | 0% |
| Auto Adjust Settings | Whether the settings of the game are auto adjusted depending on the map | Toggle | False |
| Half Vision On Small Maps | Whether the Vision is automatically halved on smaller maps | Toggle | False |
| Small Maps Decreased Cooldowns | How much less time the cooldowns are set to for smaller maps | Time | 0s |
| Small Maps Increased Short Tasks | How many extra short tasks when the map is smaller maps | Number | 0 |
| Small Maps Increased Long Tasks | How many extra long tasks when the map is smaller maps | Number | 0 |
| Large Maps Decreased Short Tasks | How many less short tasks when the map is larger maps | Number | 0 |
| Large Maps Decreased Long Tasks | How many less long tasks when the map is larger maps | Number | 0 |
| Large Maps Increased Cooldowns | How much more time the cooldowns are set to for larger maps | Time | 0s |
| Random Player Spawns | Self descriptive | String | Disabled |

## Better Sabotage Settings

| Name | Description | Type | Default |
|------|-------------|------|---------|
| Camouflaged Comms | Whether everyone becomes camouflaged when Comms are sabotaged | Toggle | True |
| ┗ Camouflaged Meetings | Whether everyone becomes camouflaged when a meeting is called when Comms are sabotaged | Toggle | False |
| Oxygen Sabotage Slows Down Players | Self descriptive | Toggle | True |
| Reactor Sabotage Shakes The Screen By | Self descriptive | Percentage | 30% |
| Night Vision Cameras | When lights are sabotaged, the cameras turn on night vision mode | Toggle | True |
| Evils Ignore Night Vision | Self descriptive | Toggle | False |

## Better Skeld Settings

| Name | Description | Type | Default |
|------|-------------|------|---------|
| Enable Better Skeld Changes | Self descriptive | Toggle | True |
| Changed Vent Layout | Optimizes the vent layout on Skeld | Toggle | False |
| Reactor Meltdown Countdown | What is the countdown for the reactor sabotage | Time | 60s |
| Oxygen Depletion Countdown | What is the countdown for the O2 sabotage | Time | 60s |

## Better Mira HQ Settings

| Name | Description | Type | Default |
|------|-------------|------|---------|
| Enable Better Mira HQ Changes | Self descriptive | Toggle | True |
| Changed Vent Layout | Optimizes the vent layout on Mira HQ | Toggle | False |
| Reactor Meltdown Countdown | What is the countdown for the reactor sabotage | Time | 60s |
| Oxygen Depletion Countdown | What is the countdown for the O2 sabotage | Time | 60s |

## Better Polus Settings

| Name | Description | Type | Default |
|------|-------------|------|---------|
| Enable Better Polus Changes | Self descriptive | Toggle | True |
| Changed Vent Layout | Optimizes the vent layout on Polus | Toggle | False |
| Vitals Moved to Lab | Whether the Vitals panel is moved into the Laboratory | Toggle | False |
| Cold Temp Moved to Death Valley | Whether the cold temperature task is moved to death valley | Toggle | False |
| Reboot Wifi and Chart Course Swapped | Whether the Reboot Wifi and Chart Course swap locations | Toggle | False |
| Seismic Stabiliser Malfunction Countdown | What is the countdown for the seismic sabotage | Time | 60s |

## Better Airship Settings

| Name | Description | Type | Default |
|------|-------------|------|---------|
| Enable Better Airship Changes | Self descriptive | Toggle | True |
| Spawn Type | Decides how spawns on Airship are handled | String | Normal |
| Move Fuel | Moves the refuel station elsewhere on the map | Toggle | False |
| Move Vitals | Moves vitals elsewhere on the map | Toggle | False |
| Move Divert Power | Moves the divert power station elsewhere on the map | Toggle | False |
| Move Admin Table | Moves admin map elsewhere on the map | String | Don't Move |
| Move Electrical | Moves the electrical lights station elsewhere on the map | String | Don't Move |
| Min Time For Door Swipe | What is the minimum time required for the card swipe to be correct | Time | 60s |
| Heli Crash Countdown | What is the countdown for the helicopter crash sabotage | Time | 60s |

## Better Fungle Settings

| Name | Description | Type | Default |
|------|-------------|------|---------|
| Enable Better Fungle Changes | Self descriptive | Toggle | True |
| Reactor Meltdown Countdown | What is the countdown for the reactor sabotage | Time | 60s |
| Mushroom Mixup Timer | How long does the Mushroom Mixup sabotage last | Time | 10s |

## Custom Client Side Options

| Name | Description | Type | Default |
|------|-------------|------|---------|
| Disable Level Icons | Whether all level icons are removed in meetings | Toggle | False |
| White Nameplates | Whether all decorative nameplates are disabled in meetings | Toggle | False |
| Enable Lighter Darker Colors | Whether all players have their color types visible | Toggle | True |
| Custom Crew Colors | Toggles whether the roles from the Crew faction have a color unique to them | Toggle | True |
| Custom Neutral Colors | Toggles whether the roles from the Neutral faction have a color unique to them | Toggle | True |
| Custom Intruder Colors | Toggles whether the roles from the Intruder faction have a color unique to them | Toggle | True |
| Custom Syndicate Colors | Toggles whether the roles from the Syndicate faction have a color unique to them | Toggle | True |
| Custom Ability Colors | Toggles whether abilities have a color unique to them | Toggle | True |
| Custom Modifier Colors | Toggles whether modifiers have a color unique to them | Toggle | True |
| Custom Objectifier Colors | Toggles whether objectifiers have a color unique to them | Toggle | True |
| Custom Ejection Messages | Just jokes | Toggle | False |