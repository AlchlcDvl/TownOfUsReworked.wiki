Here is a list of all changes made since first release, going from most recent to earliest.

## 0.7.0

New!
- Recode: The custom options have been given a full recode to work even better than before and include many new features and different new options
- Recode: The guessing menu now has a mew look and behaviour
- Recode: Changed up how the debugger behaves and added even more functionality
- Addition: Colourblind now has grayscale vision
- Addition: Added new role list buckets: Non-Crew, Non-Intruder, Non-Syndicate, Non-Neutral and Factioned Evils (Intruders + Syndicate)
- Addition: Added a new /ignore chat command to make it so that a specific player's messages no longer show up for you (use /uningnore to do the opposite)
- Addition: Added some sounds
- Return: Reporting bodies now spreads infections and douses (I had removed it a while back due to bugs, but it's back now)

Changes!
- Improvement: Touched up on some outdated code to ensure they all function better
- Rename: Objectifiers have now been renamed to Dispositions, due to the new name being more fitting
- Change: Jackal recruits can now need to only be of opposite factions so it has more flexible matchups
- Change: Shifter now has a player menu to swap through to prevent auto confirms
- Change: Bastion can now spawn in Killing Only
- Change: Raised the min player requirement for Jackal spawn from 6 to 7
- Change: Neutral defecting Spellslingers and Rebel-Spellslingers can now win solo by spellbinding everyone
- Change: Blocks are now only revealed when you try to do something to avoid identification of blockers (yes, Banshee too because it's funny)
- Change: The kill animation now has a colored background (now that I know how to change this, be prepared for some pseudo-custom kill animations)
- Change: You can now whisper players by name by doing /w (Player Name in brackets)
- Change: Volatile's sound effects array will only increase as the game session goes on, giving it added depth
- Nerf: Dracula can now only convert once per round (because it was the only NN role that wasn't limited in its conversions)
- Revert: Partially reverted changes to custom colors because it has a hand in the fps issue
- Removed: Removed the /setcolor chat command due to it being essentially useless
- Update: Updated to Among Us 2024.10.29
- Update: Updated to BepInEx 6.0.0-pre.2
- Update: Updated to Reactor 2.3.1

Fixes!
- Critical: Fixed the rare instance where the host may lag a lot when a round starts
- Critical: Fixed some roles having no ability cooldowns
- Critical: Fixed venting being broken
- Role: Fixed Altruist and Necromancer being able to skip the resurrection time by clicking the ability button again
- Role: Fixed Betrayer being unable to kill
- Role: Fixed target selection for targeting neutral roles
- Role + Ability: Fixed Herbalists (Fungle Miners) being unguessable
- Role + Ability: Fixed Snitch and Revealer not revealing Neutrals like they should
- Ability: Fixed the edge case where Swapper swaps didn't appear to be correctly selected
- Ability: Fixed a tiny issue with handling Assassin
- Disposition: Fixed Fanatics not being converted upon attacks
- Disposition: Fixed up some niche end game scenarios regarding Defector
- Visual: Fixed ability buttons appearing and disappearing incorrectly
- General: Fixed spawning in forbidden places with Random Spawns on (somewhat)
- General: Fixed dead players not being able to see roles even with the setting turned on
- General: Some fixes with cosmetics
- General: Fixed some issues with button initialisation breaking role gen somehow (it's a bandaid fix, a proper fix will come later)
- General: Made some more fixes for base game Hide and Seek
- General: Fixed Submerged updater not actually checking for updates
- General: Fixed not being able to get achievements for kills (why would you even want this only god knows)
- General: Fixed body locations being shown of players who have been revived
- General: Fixed the accidental usage of the wrong options in a lot of places
- General: Fixed the auto updater not clearing out old versions properly
- General: Fixed the occasional small bugs here and there

Known Bugs :(
- Critically slow fps for everyone, with the host having it the worst, a fix is in progress and the severity has been considerably reduced
- Loading settings for the first time makes the text appear a bit misaligned

## 0.6.6

New!
* Addition: Added options to turn off role changes for certain roles
* Addition: Added a client side option to disable other ghosts from appearing when you are dead yourself
* Addition: Added some options to control role/objectifier conversions
* Addition: Added an animation to zooming in and out
* Update: Updated codebase to C# 12
* Update: Updated the mod to Among Us v2024.3.5
* Update: Updated BepInEx to v6.0.0-be.688

Changes!
* Nerf: Alive Guardian Angels will now cancel their ongoing protections when killed
* Change: Lovers, Rivals and Linked partner assignment has been changed to support more randomisation
* Change: When changing roles as an Amnesiac, Thief or Actor, you no longer change into a transformed apocalypse role directly
* Change: Vampire Hunter is now a valid role change target for Thief
* Change: Defectors can now defect to being Neutral (and as such behave as an NK)
* Improvement: Improved how mod assets are downloaded and loaded
* Improvement: Improved on some role to role conversions regarding objectifiers
* Recode: Recoded the buttons for the n-th time to be more optimised
* Recode: Recoded how body dragging and player colors are handled

Fixes!
* Critical: Fixed Hide and Seek and Task Race just not working
* Role: Fixed Retributionist-Mediums and Mediums not mediating properly
* Role: Fixed Actors being able to get Actor in their target lists
* Role: Fixed some role conversion shenanigans with Shifter, Amnesiac, Thief and Actor
* Role: Fixed some Godfather-Mafioso and Rebel-Sidekick interactions to account for role changes
* Role: Part 2 to fixing Rebels and Godfathers being able to promote those they shouldn't
* Role: Fixed Retributionist abilities not cancelling when they should
* Objectifier: Fixed Allied factions not syncing correctly
* Objectifier: Defector no longer breaks
* Objectifier: Fixed Fanatics not converting when attacked
* Visual: Fixed Fungle zipline hands being the wrong colors
* Visual: Fixed button targets not being highlighted correctly
* General: Reduced the intro loading time a bit
* General: Resolved some more stuttering
* General: Fixed conversions incorrectly syncing after the host leaves for any reason mid*game
* General: Fixed changing lobby sizes in settings crashing the game
* General: Fixed interactions killing players directly instead of spreading pestilence like they should
* General: Fixed interaction failure not actually resetting the cooldowns to failure as they should
* General: Fixed a couple of other minor bugs

## 0.6.5
* Mega Addition: Completely recoded the asset management system, now you can customise the mod's icons however you wish!
* Addition: Added some more visual indicators for player statuses
* Optimisation: Optimised the code to run better
* Recode: Recoded client options
* Buff: Monarch is now alerted when a knight is attacked
* Buff: Jackal can now kill directly when all of their recruits are dead (including the third one)
* Buff: Glitch hacks can now render your defense useless (unless you are an Apocalypse role)
* Change: Guesses now count as an interaction, making guessers susceptible to being doused or infected
* Improvement: Greatly reduced the time it takes to load a lot of things
* Improvement: Improved how random maps are selected
* Critical Fix: The game should no longer crash during the loading screen for lower end PCs
* Role Fix: Fixed Monarch having permanent defense for as long as they have knighted someone
* Role Fix: Fixed converted Mystics not being able to turn into Seers
* Role Fix: Fixed Grenadier not flashing during their first attempt at blinding people
* Role Fix: Fixed Bastion bombs bypassing defense
* Role Fix: Fixed the Guesser guess menu being bugged out
* Role Fix: Protect uses now sync correctly between the alive and grave protect buttons for Guardian Angel
* Objectifier Fix: Fixed the Allied faction not syncing correctly
* Bug Fix: Fixed role generation sometimes freaking out
* Bug Fix: Fixed being able to call sabotages when blinded
* Bug Fix: Fixed teleports behaving weirdly sometimes
* Bug Fix: Fixed clicking on the report button using your ability instead
* Bug Fix: Fixed some more log spams (these things haunt me I swear)
* Bug Fix: Fixed Submerged breaking with the mod active
* Bug Fix: Fixed the Presets menu sometimes overlapping
* Bug Fix: Fixed the overlapping issue with client side options
* Bug Fix: Fixed some minor issues here and there
* Visual Fix: Fixed the role card incorrectly showing your attack and defense values sometimes
* Visual Fix: Fixed animations for jumping out of a vent not playing
* General Fix: Clarified a lot of outdated/missing information
* Removed: Removed the region installer from the mod, it's better being used in Mini's mod

## 0.6.4
* Update: Updated BepInEx to 6.0.0-be.682
* Addition: Added Attack and Defense values to roles, for simpler actions and explanations
* Addition: Added a loading screen
* Addition: Added next/back page buttons to guessing menus
* Addition: Added some countermeasures for the hacks that have been going around lately
* Rework: Pestilence has been reworked to work similar to Plaguebearer
* Recode: Interactions and Cosmetics have been fully recoded
* Recode: Saving and loading custom options have been recoded to be simpler to manage including being able to name your own presets (and no more slot limits!)
* Improvement: The hud buttons are a little more interactive
* Improvement: Improved the mod updater/downloader
* Improvement: LevelImpostor can now also be downloaded from the main menu
* Improvement: Bugs and bombs are now handled a little better to avoid any errors
* Improvement: Setting the "Max Fixes" setting to 0 will turn Engineers into regular venting crewmates
* Improvement: Reduced the load the mod puts for smoother gameplay
* Improvement: Scaled up the Grenadier flash range options
* Change: Ambushers and Crusaders now protect their targets too, making them double edged swords
* Critical Fix: Fixed settings being duplicated
* Critical Fix: Fixed postmortal roles not spawning in correctly
* Critical Fix: Fixed dead bodies not showing up on the meeting screen for non-hosts
* Critical Fix: Fixed the games not starting with 8 and byond players in the lobby
* Critical Fix: Fixed the "Fatal Error In GC" issue that has been plaguing us for months
* Role Fix: Fixed Whisperer conversions not syncing for persuaded players
* Role Fix: Fixed Engineer not fixing the mushroom mixup sabotage on Fungle
* Role Fix: Fixed Actor role lists not syncing correctly
* Role Fix: Fixed sometimes being unable to drag bodies as Janitor
* Bug Fix: Fixed the log spams that slowed the game down
* Bug Fix: Reduced the lobby load in times by a lot
* Bug Fix: Fixed not being able to zoom in
* Bug Fix: Fixed guess buttons not disappearing correctly
* Bug Fix: Fixed being able to lag role generation in Role List mode by setting a role list and ban list value the same
* Bug Fix: Fixed some more log spams
* Bug Fix: Fixed several desync issues
* General Fix: Fixed a couple of oversights in the code
* Visual Fix: Fixed the report button showing even when dead
* Visual Fix: Fixed the "Player does not have Town Of Us Reworked" appearing when someone is joining
* Visual Fix: Fixed the glass cracks not disappearing when switching between dead and alive players during a meeting
* Visual Fix: Fixed a small visual bug with flashlights
* Temporary Removal: Removed Submerged compatibility for now as it is really buggy, it will return next update

## 0.6.3
* Update: Updated Among Us to 2023.11.28 and BepInEx to 6.0.0-be.679
* Return: Trapper has returned with a new set of skills!
* Buff: Medic can now change who the shield is applied to
* Improvement: You can now view all active settings by pressing Left Shift + Tab
* Change: The dead body being dragged now changes sides depending on your movement
* Change: Enforcers can no longer cancel their effects (to avoid them just blowing up their targets)
* Role Fix: Fixed Monarchs being immune to interactions (alerts, infections and such)
* Role Fix: Fixed Retributionist-Medics being able to shield revealed Dictators and Mayors
* Role Fix: Fixed Retributionists being able to copy non-Crew roles (although it did nothing)
* Bug Fix: Fixed the desync caused by teleportation
* Bug Fix: Fixed several cases of log spams and general lag
* Bug Fix: Fixed morphed players having the wrong speeds
* Bug Fix: Fixed MCI sometimes randomly switching to unintended bots
* Bug Fix: Fixed sabotages sometimes behaving weirdly
* Bug Fix: Fixed being unable to open the minimap using the map button
* Visual Fix: Fixed the start button appearing disabled in lobby
* Visual Fix: Fixed fading bodies turning into solid colors while fading
* Visual Fix: Fixed target outline not working properly
* Vanilla Fix: Fixed task snapping

## 0.6.2
* Critical Fix: Fixed the occasional crash
* Bug Fix: Fixed the desync caused from cancelling delays and effects

## 0.6.1
* Improvement: The Random Spawns option has been expanded for additional options
* Improvement: Improved animations for when changing appearances
* Improvement: You can now cancel delays and effects by clicking the ability button again
* Critical Fix: Fixed not being able to vent properly in dlekS
* Bug Fix: Fixed the custom Polus Specimen and Mira Comms vents not being viable starting points for postmortal roles
* Bug Fix: Fixed the rare bug where using a Miner's vent might get you stuck in a walking animation against the wall
* Bug Fix: Hopefully fixed the role gen sorting issues
* Bug Fix: Fixed being able to carry bots over to online games from local
* Bug Fix: Fixed morphing not actually changing players' name and colorblind texts sometimes
* Bug Fix: Fixed modifiers, objectifiers and abilities sometimes appearing in the mod's Hide And Seek mode
* Visual Fix: Fixed Politician vote selection just skipping the animation
* Visual Fix: Fixed body color transitions appearing weird and sometimes turning the character black
* Potential Fix: Hopefully fixed the occasional stuttering

## 0.6.0
* Update: Updated the mod to 2023.10.24 and updated BepInEx to 6.0.0-be.674
* Update: Updated presets
* Mega Addition: dlekS is back! (credits to Galster from CrowdedMod, vents do not work and so Bastion and Miner won't spawn here for now)
* Addition: Bastion has button art now (on maps that are not Fungle)
* Addition: Anonymous Votes have been changed a bit
* Change: You can now whisper in lobby
* Change: Some hats have been turned into visors
* Change: Miner will be named Herbalist on Fungle (for consistency)
* Change: Miner and Bastion can no longer spawn when the Serial Venters option is set to no one
* Change: The role list for the Ranked preset has been changed
* Critical Fix: Fixed deaths just not deathing sometimes
* Bug Fix: Fixed meeting ability buttons weirding out when hovering over them
* Bug Fix: Fixed a minor bug with custom hats
* Bug Fix: Fixed Amnesiac and Thief weirding out when changing roles
* Bug Fix: Fixed role generation not sorting correctly
* Visual Fix: Fixed the task list showing the incorrect task location
* Role Fix: Fixed Miners and Godfather-Miners not having cooldowns

## 0.5.4
* New Role: Bastion [Crew (Killing)]
* Addition: Added night vision cameras
* Addition: You can now optionally download Submerged right from the main menu (LevelImpostor soon to follow)
* Return: Sounds effects are back
* Improvement: The death popup in Hide And Seek mode now changes to match the mode (X was converted/killed)
* Improvement: There can be multiple chat notifications for every player that chats now
* Improvement: Improved how the intro screen appears
* Improvement: The Level Impostor map option now changes to match the custom map you loaded (to be tested)
* Change: Actor can now get a randomised list (instead of a fixed one) of roles present in the game to be guessed as
* Change: Actor can no longer spawn in Role List (because it depends on Assassin which cannot spawn in Role List either)
* Change: The Assassin ability's name now changes depending on the faction it's applied to
* Change: As the Assassin, you now have to specify what type of Assassin someone is to correctly guess them
* Change: Detective now has to examine players to be able to see their footprints
* Optimisation: Improved more code handling
* Bug Fix: Fixed role generation breaking on one player
* Bug Fix: Fixed tasks not resetting properly on LevelImpostor maps (when turning into Revealer/Phantom)
* Bug Fix: Fixed games incorrectly ending
* Bug Fix: Fixed targets not being set properly
* Bug Fix: Fixed some data desync between roles
* Visual Fix: Buttons now correctly appear and disappear when opening tasks or other interactables
* Visual Fix: Fixed vanilla color names being capitalised when using colorblind mode
* Role Fix: Fixed Werewolf being able to maul at the wrong times
* Removed: Inspector (as I've come to realise, locking players to certain claims is not healthy for the mod)

## 0.5.3
* New Game Mode: Task Race - See who's the best at finishing their tasks!
* New Game Mode: Hide And Seek - Hunt or be hunted!
* New Modifier: Colorblind
* New Alignment: Intruder (Head)
* Addition: Added an intro splash text
* Addition: Added new selection options for the Role List game mode
* Addition: Added some animations for morphing and camouflaging
* Return: Custom nameplates are back
* Revert: Reverted the changes made to the auto updater
* Improvement: Improved how the player numbers and the lighter darker mentions appear
* Improvement: Improved how settings are loaded (might lead to loading issues with previously set settings)
* Improvement: Improved the sorting on role generation again
* Improvement: Improved how the invisibility animation is handled
* Change: The following alignment changes have been made - Godfather => Intruder (Head), Rebel => Syndicate (Power), Timekeeper => Syndicate (Disruption)
* Change: Seers no longer require other Seers to die in order to become Sheriffs
* Bug Fix: Fixed the side buttons overlapping with the Submerged floor change button (To be tested)
* Role Fix: Fixed Ghoul being able to kill Pestilence
* Role Fix: Fixed being unable to guess as Guesser
* Role Fix: Fixed Werewolf unable to kill
* Role Fix: Fixed Jackal being able to recruit players at the start of the game, even if they have both spawning recruits
* Potential Fix: Attempt number 4 at trying to reduce the "Fatal Error in GC" error

## 0.5.2
* Return: Custom visors are back
* Recode: Recoded how buttons are handled
* Recode: Recoded the many RPCs between roles
* Change: Being revived/resurrected now resets your cooldowns (to avoid the revived people killing their killers immediately)
* Change: Bugs and Bombs can no longer overlap ranges
* Change: Changed the abbreviation of "Crew (Protective)" to "CrP" because the original abbreviation is a practice no one supports
* Change: Warper can now spawn in Airship, Submerged and LevelImpostor maps
* Nerf: Jesters and Executioners can no longer kill more than one player
* Improvement: Postmortal roles that are not clicked will only see camouflaged players
* General Fix: Fixed some issues with game logic
* Visual Fix: Fixed Retributionist and Operative seeing double numbers when whispering is turned on
* Visual Fix: Fixed the meeting timer sometimes being spammed with the page count
* Visual Fix: Fixed Janitor having the incorrect intro text
* Visual Fix: Fixed text run off in the hats and visors menus
* Visual Fix: Fixed appearance changes not changing the players names
* Role Fix: Fixed Vigilantes being unable to target Crew

## 0.5.1
* Update: Updated BepInEx to 6.0.0-be.673
* Addition: Ability delays animate the button a little differently
* Improvement: Improved how custom options and buttons are visually handled
* Improvement: Improved how layers are sorted for even more guaranteed randomness
* Optimisation: The code was optimised even more
* Critical Fix: Fixed games sometimes not starting properly
* Role Fix: Fixed Medium and Retributionist-Medium mediates behaving weirdly

## 0.5.0
* Mega Addition: Translations (WIP)
* Addition: Added free ban slots for Crewmate, Impostor and Anarchist for the Role List game mode
* Addition: Phantom, Ghoul, Banshee and Revealer spawns can now be toggled on for the Role List game mode
* Addition: Added a game filter tag for modded games on the official servers
* Overhaul: Overhauled how custom options work
* Nerf: Retributionists using a Vigilante's ability will also decrease their ability usage upon killing someone
* Nerf: Reviving a winning Troll now disables their win (meaning they have to be killed again to win :trol)
* Change: Crewmate, Anarchist and Impostor are now included in the Random Faction slot
* Change: Pestilence/Plaguebearer win screen has been changed (to make way for future roles of similar types)
* Change: Dying and getting revived now resets your status as a doused/infected/spelled player
* Change: Warper no longer spawns on Submerged or on Level Impostor maps (mainly because it's hard to set precise locations for post-CD warping there)
* Improvement: Improved how the meeting button appears to those who cannot call a meeting
* Improvement: Pressing A, D or the Right/Left arrows will now cycle through the cameras on Polus
* Improvement: Improved how chat commands are handled (and are even dynamic now!)
* Improvement: Task outlines now match the color of your role
* Improvement: Improved how the auto updater works (and removed Submerged auto updater for now)
* Improvement: Added an aborter for if the mod detects any other mods that are not Submerged or LevelImpostor (mainly to avoid having games breaking/corrupting because of conflicting mods)
* Improvement: Added some code here and there to improve performance
* Critical Fix: Fixed games not ending when everyone died
* Critical Fix: Fixed the issue where the game would end in no one's victory when 0 crew spawned and a meeting is called
* Vanilla Fix: The colorblind text now updates according properly regarding seeing them through walls
* General Fix: Corrected some parts of the mod
* Bug Fix: Fixed even more log spam
* Bug Fix: Fixed failed conversions sometimes appearing to be converted to non-host players
* Bug Fix: Fixed some issues with other win conditions
* Bug Fix: Fixed chat messages not color coding properly when needed
* Bug Fix: Fixed the chaos preset breaking settings if you don't have LevelImposter or Submerged
* Bug Fix: Fixed the issue where the scrollbar would freak out
* Bug Fix: Fixed the strange desync with RPCs and strings (like issues with whispering and guesses)
* Bug Fix: Fixed shapeshifts not working (for like the 10th time)
* Visual Fix: Fixed the highlight staying permanent for some reason on the role lists menu button in the game settings menu
* Visual Fix: Fixed the mod logo being visible when the credits screen is active
* Visual Fix: Fixed Drunkard appearing to have 2 colors in the wiki entries
* Visual Fix: Fixed the Sabotage and Vent buttons not disappearing when the minimap is opened
* Role Fix: Fixed Amnesiacs and Thieves from not winning or ending the game when they change roles
* Role Fix: Fixed Rebel-Crusaders not actually being able to crusade
* Role Fix: Fixed Spellslinger somehow winning the game beyond death without doing anything
* Role Fix: Fixed Plaguebearers being unable to infect the host by any way (and thus being unable to transform into Pestilence)
* Potential Fix: Attempted fix for the occasional "Fatal Error In GC" error

## 0.4.5
* Addition: Added Better Mira HQ options
* Addition: You are are told who is the host (for situations where people start asking who's the host)
* Buff: Vampire Hunters are now notified if the one they killed was actually an Undead or not
* Buff: Coroners are no longer fooled by frames
* Optimisation: The code was optimised a bit more
* Change: Random maps option has been merged into the Map option (it's the last one in the set of values)
* Completion: The mod is now fully compatible with Submerged
* Improvement: Role generation is now even more randomisable (meaning repetitive games are less likely to happen)
* Improvement: Your discord activity presence now reflects the mod being active
* Improvement: Improved how other better map options are handled
* General Fix: Fixed some inconsistencies within the settings
* Bug Fix: Fixed the win condition of objectifiers not showing up on their wiki pages
* Bug Fix: Fixed ability buttons stacking when switching between robots during a meeting
* Bug Fix: Fixed weird target assignment for Lovers, Linked and Rivals
* Bug Fix: Fixed being able to guess even after voting has been completed
* Bug Fix: Fixed the occasional log spam
* Visual Fix: Fixed Swapper swaps not appearing to swap
* Visual Fix: Fixed sabotage flashes not occurring after a custom flash
* Role Fix: Fixed Retributionist actions not being up to date with the roles they are mimicking
* Removal: Removed some Better Airship settings

## 0.4.4
* Change: The numbers on the admin table now reflect the player's ID rather than their outfit color id for Operative and Retributionist (to avoid confusion with multiple same color players)
* Change: Operative and Retributionist color blind help is now tied to the vanilla colorblind setting
* Optimisation: The code for all layers have been improved
* Improvement: You are now told if you are recruited in the intro screen
* Improvement: Whisperers and members of the Sect now know how much percentage is left to convert someone
* Improvement: Improved how cooldowns are handled
* Big Critical Fix: Fixed being unable to play on any servers (only impostor servers right now, official servers fix is soon to come)
* Critical Fix: Fixed Whisperer being unable to convert players
* Visual Fix: Fixed some mod options layering issues in the main menu
* Objectifier Fix: Fixed Allied Neutral Killers being unable the sabotage when they should
* Objectifier Fix: Fixed Traitor and Defector conversions being inconsistent between players
* Removal: Removed Flincher because it's boring now, farewell soldier :saluting_face:

## 0.4.3
* Update: Updated presets
* Optimisation: The code was optimised in certain parts
* Improvement: Improved how Operative bugs and Bomber bombs are handled
* Critical Fix: Fixed teleporting crashing games
* Bug Fix: Fixed meeting results not being sent to roles with meeting info (like Operative and Coroner)

## 0.4.2
* New Game Mode: New way to edit the role generation yourself! Role Lists! (also includes the ability to ban the spawning of up to 5 roles)
* New Objectifier: Linked
* Addition: Added a custom cursor
* Addition: Added a welcoming message to get started when joining a lobby
* Addition: Added Warper lore
* Addition: Added some more settings
* Addition: Added even more parameters for hat customisation
* Completion: Finished compatibility with LevelImpostor (Submerged refuses to work with the mod)
* Update: Updated dependencies, updated mod to v2023.7.12 and merged fixes from v5.0.0
* Merge: Merged the Region Install mod into this mod
* Rework: Certain NE roles with targets now have toggle-able options for letting rng decide their targets
* Buff: Assassin can now be given to Neutral (Harbinger) roles
* Buff: With the Chaos Drive, the Collider can now charge themselves to kill those they marked
* Buff: Blocking players now renders them unable to open anything, not just not letting them use their abilities (yes I just want to be a troll)
* Buff: Bounty Hunters can now request players to set a target for them (only if the options for letting them pick a target is on)
* Buff: Made Actor more likely to win by making them able to win by being guessed as a role that's not in the game and their inspector results change based on their target role
* Nerf: Intruders/Syndicate can no longer sabotage if everyone from their faction is dead
* Nerf: Crew can no longer win by tasks if all of them are dead
* Change: Juggernaut can no longer get the Ruthless ability (because it already gets the ability when reaching 4 kills)
* Change: Radar will now also point towards the closest body if it happens to be closer than the closest alive player
* Change: Split the "Assassin Is Unique" setting into settings for each faction
* Change: A Retributionist's inspector results now change based on the role they are mimicking
* Recode: The in-game wiki has received a full recode (WIP)
* Recode: The role gen has been slightly recoded again for like the 30th time (I promise they get better with each change)
* Return: Executioner, Guardian Angel and Guesser automatically get their targets again, but can be toggled to pick their own targets
* Return: Custom hats are back (nameplates and visors soon to follow)
* Big Improvement: Added a stalemate detector to avoid unwinnable situations
* Improvement: Improved how ability buttons are handled in online games and fixed a couple of bugs relating to them
* Improvement: Slightly improved version control to be a bit more lightweight
* Improvement: Added page counters to the custom player selection menus and the vitals menus (bottom right)
* Improvement: Changed up how game settings look like in lobby (inspired by the game options in Project Lotus)
* Improvement: You can now move backwards in the settings pages by pressing the Backspace button
* Improvement: Clicking on players/dead bodies will trigger the first clickable button before executing the rest (for the mouse point and click players)
* Improvement: Random Spawns now also include vent positions, so people are less likely to be sent to the same place
* Improvement: Improved how custom meeting ability buttons and their cooldowns are handled
* Improvement: Messages are now color coded if possible
* Improvement: Settings now auto update their visibility based on which settings are active
* Improvement: Heavily worked on how information between players are handled, hopefully this fixes some lag/desync issues
* Optimisation: Improved some code here and there to smoothen out the mod
* Critical Fix: Fixed several bugs with playing on Hide And Seek (not sure why you'd want to play Hide And Seek on this mod but ok)
* Critical Fix: Added rate limits to role gen to prevent hosts from occasionally crashing on lower player numbers
* Critical Fix: Fixed games ending even with Neutral (Harbinger) and (Apocalypse) roles still alive against other factions
* Critical Fix: Fixed Syndicate (Killing) roles getting kills buttons when receiving the Chaos Drive
* Vanilla Fix: Players who dc now update in the meeting correctly
* Vanilla Fix: Fixed dying/game starting not updating the HUD correctly
* Bug Fix: Fixed a couple of underlying issues with button cooldowns
* Bug Fix: Fixed being unable to set the lobby size below 5 in the lobby making menu
* Bug Fix: Fixed Oxygen sabotage slowing down players forever
* Bug Fix: Fixed random arrows appearing to trail you
* Bug Fix: Fixed the count settings incorrectly updating for Lovers, Rivals and Mafia
* Bug Fix: Fixed Bounty Hunters getting their own Mafia members as targets
* Bug Fix: Fixed a couple of minor bugs here and there
* Bug Fix: Fixed being able to talk before the game announcements begin
* Bug Fix: Fixed switching between Robots not disabling the chat
* Bug Fix: Fixed the 'Task Bar Updates' settings being wrong
* Bug Fix: Fixed chat not disappearing when switching between dead and alive players
* Bug Fix: Fixed the kick and ban chat commands from not working as intended
* Bug Fix: Fixed Plaguebearer/Pestilence somehow spawning way too often
* Visual Fix: The roleblock icons no longer appear to drag on the screen
* Visual Fix: Fixed a couple of layering issues with the spectate, help and game settings buttons
* Visual Fix: Fixed the intro screens for some roles being a little off
* Visual Fix: Fixed player names sometimes not updating correctly for Mafia, Lovers and Rivals in meetings
* Visual Fix: Fixed Assassin menus having transparent buttons and the exit button being blown out of proportion
* Role Fix: Fixed Promoted Godfather effects never ending
* Role Fix: Fixed Collider bypassing basically every form of defense
* Role Fix: Fixed Consort and Consort-Godfathers not being able to deselect targets
* Removal: Removed some debugging statements I forgot to remove earlier

## 0.4.1
* Update: Updated MCI
* Addition: A lot more buttons have their sprites now
* Addition: There can now be multiple Revealers, Banshees, Ghouls and Phantoms
* Buff: Actor now becomes a role from the role list they were supposed to be guessed as when all guessing capable players have died
* Improvement: Layer count and chance settings have been merged into one setting type
* Critical Fix: Fixed Crew-Allied Neutral Killers being shown who the other Crew are in the intro screen
* Critical Fix: Fixed Spellslinger not ending the game when needed
* Critical Fix: Fixed games not ending with a Guardian Angel without a target active
* Visual Fix: Fixed the vent button disappearing when role blocked
* Visual Fix: Fixed the Engrish in some parts of the mod
* Visual Fix: Fixed outlines persisting on targets after death
* Bug Fix: Fixed decreasing the lobby size not kicking players when needed
* Bug Fix: Fixed arrows not updating correctly
* Bug Fix: Fixed being unable to change the lobby size when opening up a lobby
* Bug Fix: Fixed Footprints only spawning the left/right foot for each person
* Bug Fix: Fixed some issues with button targeting
* Bug Fix: Fixed the Chat Cooldown option not actually changing up the chat cooldown
* Role Fix: Fixed Neutral (Neophyte) roles being appointed as the Jackal's Recruits
* Role Fix: Fixed Ghouls not spawning in
* Role Fix: Fixed Shifters constantly dying upon failing to shift
* Objectifier Fix: Fixed unturned Defectors appearing twice on the Victory screen
* Ability Fix: Fixed the sheer amount of Assassins being assigned in All Any
* Ability Fix: Fixed Neutral Assassins not spawning

## 0.4.0
* Update: Merged changes from v4.0.6 of ToU-R
* Update: Updated the mod to v2023.6.13
* Update: Updated BepInEx to be.670
* Update: Updated Reactor to 2.2.0-ci.234
* Addition: Added the "Avoid Neutral Kingmakers" option which disables Survivors and Guardian Angels and kills off any Neutral (Evil) role after finishing their objective
* Recode: Role generation and Chat commands have been recoded
* Recode: Roleblocks have also received a slight recode
* Buff: Coroner reference bodies now stack on top of each other and there is no longer a compare limit
* Buff: Executioners, Guessers and Guardian Angels can pick their own targets within the first 2 rounds (to avoid having their chosen targets die early)
* Nerf: Medics who haven't shielded yet can no longer shield revealed Mayors and Dictators
* Improvement: Improved how players and chat messages are handled
* Improvement: Added meeting compatibility to MCI so that switching between players during meetings is possible
* Improvement: Disconnected players are now also added to the end game summary
* Visual Fix: Fixed player visors sometimes being blue in color in meetings
* Visual Fix: Fixed the Use button inverting colors when near a non-task interactable
* Visual Fix: Fixed the intro fade sometimes disappearing
* Bug Fix: Fixed shields not breaking properly
* Bug Fix: Fixed colors occasionally bugging out
* Bug Fix: Fixed Janitor and Godfather-Janitors teleporting bodies when dragging them
* Bug Fix: Fixed incorrect guessing results being displayed
* Bug Fix: Fixed players being warped into walls
* Role Fix: Fixed Amnesiac, Shifter and Thief role changing bugging out buttons
* Role Fix: Fixed Godfather and Rebel being able promote those they shouldn't
* Temporary Removal: Custom cosmetics have been removed on account of the update, they'll return when I can fix the bugs relating to them
* Removal: Removed the "Min" setting for all role alignments, they bug out role gen a lot so only the min setting for the factions and layers exist

## 0.3.1
* Addition: Added /subfactioninfo and /otherinfo commands for more details about the mod
* Addition: Added an FPS tracker
* Change: Players being transported/warped are now susceptible to everything during the animation (that means team killing is possible)
* Improvement: Improved how body reports, role cards and colors are handled
* Improvement: Added more parameters to customise cosmetics
* Improvement: Updated the info in the in-game wiki to include meanings of the symbols next to players' names
* Improvement: Improved how shield breaking is handled
* Critical Fix: Fixed role cards crashing the game upon opening
* Critical Fix: Fixed the end game summary not showing sometimes and therefore making the game unplayable
* Vanilla Fix: Fixed the horrid log spam during games and potential stuttering
* Bug Fix: Fixed being able to zoom out on game start
* Bug Fix: Fixed non-role layers having their texts appear strange in the role card
* Bug Fix: Fixed roles not changing when they are supposed to (Like Executioner to Jester)
* Bug Fix: Fixed postmortal roles sometimes weirding out while doing tasks
* Bug Fix: Fixed arrow blips being updated on other people's maps
* Visual Fix: Fixed the skip button always being visible
* Visual Fix: Fixed typos in the wiki
* Visual Fix: Fixed Dictator hammer icons being the other way round
* Role Fix: Fixed Thief not stealing the roles of those they guessed
* Role Fix: Fixed Monarch knighting cooldown not resetting
* Role Fix: Fixed the incorrect scaling of the transport animation
* Role Fix: Fixed Rebel/Godfather promotions behaving weirdly
* Role Fix: Fixed non former Drunkard Rebels being able to confuse players
* Role Fix; Fixed Banshee's role history being spammed
* Ability Fix: Fixed Assassins being unable to guess after playing for a while

## 0.3.0
* New Modifiers: Astral, Yeller
* Buff: Dead bodies are now camouflaged along with players
* Buff: Jackal can now spawn with Neutral (Benign) roles as the good recruits and Neutral (Evil) and (Harbinger) roles as the evil recruits
* Nerf: Assassin and Guesser can no longer guess Crew (Investigative) roles and has been made optional for Assassin (to actually make the game social deduction and not "stfu and play")
* Change: Monarch protection now extends to as long as someone is knighted and not that any of the knighted players is Crew
* Change: Guardian Angels can no longer have Neutral (Evil) targets
* Change: Guesser can no longer get Crew (Investigative) targets
* Change: Mystic's subfaction checks now compare to the Mystic's own subfaction, rather than the default one (in case of a converted Mystic)
* Improvement: Swapping animation now swaps everything
* Improvement: Minor improvements were made to the role card and the task
* Improvement: Custom cosmetics now update (in case I ever decide to change up how a hat appears)
* Improvement: Improved how roles with targets are assigned their targets
* Improvement: String options now looks like the vanilla map option
* Improvement: Improved how Role Cards are handled
* Visual Fix: Fixed the sabotage button being visible when in a meeting
* Critical Fix: Fixed the mod sometimes not loading
* Bug Fix: Fixed being able to see the roles of players right after dying using the Haunt Menu
* Bug Fix: Fixed colorblind support for Operative being applied to all roles
* Bug Fix: Fixed the issue where the options menu would spasm out of control and then stop letting you switch tabs
* Bug Fix: Fixed some Neutral (Evil) roles ending the game even with the Neutral Evils End Game setting is off
* Bug Fix: Fixed Lovers and Rivals not spawning
* Bug Fix: Fixed the local player's colors not updating for themselves but for everyone else
* Role Fix: Fixed Silencer and Promoted Rebel cooldowns from not resetting correctly
* Role Fix: Fixed Actor getting role lists that cannot be guessed
* Role Fix: Fixed Survivors and Guardian Angels not winning
* Potential Fix: Fixed the updater not working as intended
* Removed: Removed the outline around the role names because it makes them look a little bloated during the intro scene

## 0.2.5
* New Role: Silencer [Syndicate (Disruption)]
* Return: Time Lord and Time Master are back, and more vengeful then ever as the Timekeeper [Syndicate (Power)]!
* Return: Neutral (Evil) roles now end the game again, but this is togglable
* Addition: Added a credits button to the main menu
* Finished: Role cards are now complete
* Buff: Players with the Torch ability can now see the silhouette of invisible players
* Buff: VIP dying will now create an arrow pointing towards the VIP's body
* Buff: Thief can now guess players as killing roles to steal their roles (yes, I took the idea from The Other Roles)
* Change: Collider's Inspector results are now Unseen rather than MovesAround
* Recode: Medium has been recoded a little bit for better functionality
* Recode: Shapeshifts have been recoded again along with appearances being handled even better than before
* Improvement: Transport and Warp animation sizes now scale with the size of the teleported player
* Improvement: Improved how arrows and map blips are handled
* Improvement: Some parts were improved internally
* Improvement: Improved how kills are handled
* Improvement: Improved Level Impostor compatibility (WIP)
* Visual Fix: Fixed the intro messages being clipped off screen for some roles
* Critical Fix: Fixed Giant and Dwarf crashing the game upon game start
* Critical Fix: Fixed cosmetics not loading correctly
* Bug Fix: Fixed Radar and Tiebreaker not being assigned
* Bug Fix: Fixed only one player being shaken when blackmailed players are revealed
* Bug Fix: Fixed some RPC spamming regarding kills
* Role Fix: Fixed Glitch being unable to hack
* Role Fix: Fixed Drunkard-Rebels not inverting players' controls
* Role Fix: Fixed Drunkard inverting controls of players forever
* Role Fix: Fixed winning Cannibals not showing up on the win screen
* Role Fix: Guardian Angel, Bounty Hunter, Executioner and Guesser can no longer get their Lover/Rival as targets
* Role Fix: Fixed Dictator not dying for all players upon misfiring on Crew
* Objectifier Fix: Fixed Syndicate defected Intruders being able to see the sabotage button
* Objectifier Fix: Fixed Defectors not letting the games end properly
* Objectifier Fix: Fixed only 1 Mafia spawning

## 0.2.4
* New Objectifier: Defector
* New Alignments: Neutral (Harbinger) and Neutral (Apocalypse)
* Addition: Added some secret role alignments, try seeing how to get them (hint: betrayal and change)
* Addition: Some actions are now animated
* Addition: Added a button to be able to see what settings are there in game
* Addition: Role cards: this is where the info about your role goes instead of the task list (WIP)
* Buff: Ruthless and Ninja can now be assigned to Crew (Killing) roles and those with the Corrupted objectifier
* Nerf: Intruders and Syndicate with Ruthless can no longer convert Fanatics
* Change: Plaguebearer can no longer get Allied
* Improvement: Improved how appearance changes are handled
* Improvement: Added a logo next to the ping tracker (thanks to @Jsushi7)
* Improvement: Improved the layout of the main menu (inspired by the main menu changes made by @Zeo666 in All The Roles)
* Improvement: The task counter has been moved from your name to the task tab
* Improvement: The zooming buttons are now smaller and moved to a different location
* Improvement: The in-game wiki has received a slight recode
* Improvement: You no longer know the status of players until the meeting after your death (to avoid players coming back to life and ratting everyone out)
* Improvement: Improved the footprint graphics for Detectives and Retributionist-Detectives
* Bug Fix: Fixed the spectate button opening up the haunting menu
* Bug Fix: Fixed being unable to leave vents
* Bug Fix: Fixed vision not updating correctly when switching between dead and alive players using MCI
* Bug Fix: Fixed Pestilence spawning instead of Plaguebearer with the Pestilence Spawn option is turned off
* Visual Fix: Fixed ghosts being unable to see the names and roles of players through walls with the obstruct names option turned on
* Role Fix: Fixed the Concealer's target staying invisible forever
* Role Fix: Fixed the Guesser's target's alignment hint having text hex code color control
* Role Fix: Fixed Bounty Hunter being shown their target on the intro screen
* Role Fix: Fixed Dracula and Jackal killing those they are trying to convert
* Role Fix: Fixed turning betrayer being spammed in the end game summary
* Ability Fix: Fixed killing Politicians being unable to vote players
* Removal: The lobby timer because it's kind of useless as most people play on modded servers anyways, which don't expire

## 0.2.3
* Nerf: Reporting a body while being flashed yields no results for the Coroner and the Retributionist-Coroner
* Addition: Added "Hide Obstructed Player Names" option so that you don't see players' names through walls
* Improvement: Improved some RPC handling between roles
* Improvement: Reduced the mod size even more, god I love doing this
* Critical Fix: Fixed custom cosmetics not loading
* Visual Fix: Fixed the hat and visor tabs not displaying cosmetics
* Ability Fix: Fixed Ninja appearing invisible (ironic, I know)

## 0.2.2
* Critical Fix: Fixed the sudden issue of players just not dying at all
* Temporary Removal: Custom cosmetics are temporarily removed till I figure out why they aren't loading

## 0.2.1
* New Preset: Ranked
* Return: Drunkard's back, new and improved!
* Return: Cosmetic sections are back
* Addition: Added the /summary (or /sum for short) command for being able to see the game summary of the previous game when in lobby
* Addition: Dwarf and Giant were changed internally, mix and match with the settings to find things out ;)
* Buff: Completing tasks restores a charge for roles with limited uses
* Buff: On low player counts, Amnesiac now becomes a Thief
* Buff: Monarchs with alive knights now cannot be killed as long as one of the alive knights is Crew (Ruthless still bypasses this)
* Nerf: Clicking a Revealer who has finished their tasks now disables their ability
* Nerf: Everyone is told who has been spelled during meetings, so at least the dangers of Spellslinger is known
* Nerf: Misfiring on a framed innocent player will no longer kill the Vigilante, unless the Misfire setting is turned on
* Recode: Cosmetic handling was recoded to work like how The Other Roles does it
* Optimisation: Some code was optimised
* Improvement: Turned Traitors and Fanatics with the Assassin ability now have their guessing menus updated to their new factions
* Improvement: Added a paging behaviour for the guessing menu, to prevent guess buttons going off-screen
* Improvement: The mod's weight has been heavily reduced
* Improvement: Improved player targeting some more
* Change: Teleporter's color was changed because it was too close to the Grenadier's green
* Critical Fix: Fixed Airship crashing players when loading in
* Bug Fix: Fixed the weird issue with blank abilities appearing
* Bug Fix: Fixed being able to target dead players and postmortal roles
* Bug Fix: Fixed loading presets not actually closing the option menu
* Bug Fix: Changing the screen resolution no longer clips the settings out of bounds
* Bug Fix: Fixed players being assigned multiple abilities
* Modifier Fix: Fixed Volatile weirding out the spawn in sequence
* Objectifier Fix: Fixed Corrupted being unable to kill players
* Ability Fix: Fixed Multitasker not making the task windows transparent
* Role + Ability Fix: Fixed the weird scaling of the guessing menu (it looped the size for every button added lmao, making it smaller with each possible guess added)
* Role Fix: Fixed incorrect distance scaling for a lot of roles
* Role Fix: Fixed Anarchist's kill cooldown not resetting correctly
* Role Fix: Fixed Stalker's Stalk button not appearing
* Role Fix: Fixed (Collider/Spellslinger/Stalker)-Rebels not having their buttons
* Role Fix: Fixed Executioner being unable to doom players
* Role Fix: Fixed Jester being unable to haunt players
* Role Fix: Fixed Bomber and Enforcer bomb kills being marked as suicides
* Role Fix: Enforcer can no longer place bombs on their teammates
* Role Fix: Fixed Spellslinger not being able to see who they spelled
* Role Fix: Fixed Tracker-Retributionist's Track button not updating
* Role Fix: Retributionist's ability uses now update correctly
* Potential Fix: Lag on the cosmetics screen and the cosmetic icons not having the hats in them

## 0.2.0
* New Roles: Monarch, Dictator [Crew (Sovereign)]
* New Role: Spellslinger [Syndicate (Power)]
* New Role: Collider [Syndicate (Killing)]
* New Role: Stalker [Syndicate (Support)]
* New Objectifier: Mafia
* New Preset: Last Used - This preset always loads the settings you last played with in your previous Among Us session
* Addition: 2 new nameplates
* Buff: Added an optional buff for Arsonist to cremate ignited bodies
* Buff: Cryomaniac's last killer kill ability has been given its own kill button
* Nerf: The number of assassinations are now linked between all Assassins
* Recode: Guesser and Assassin have been recoded to work like in The Other Roles
* Rework: Mayor now works the same as its Town Of Salem counterpart
* Rework: Politician has been fused with the original Mayor and was changed into an ability
* Rework: Swapper is now an ability
* Change: Changed the Shapeshifter color as it's too dark
* Completion: Inspector results are now finished
* Improvement: The Stalemate screen will now include any Neutral (Evil) role that has won
* Improvement: Improved Chaos Drive assignment between players
* Improvement: Improved how task completion is handled
* Improvement: Improved how guesses are handled
* Improvement: All actions now occur within their respective layers to hopefully reduce the lag
* Improvement: Increased the size of the changelogs for better readability
* Improvement: Improved how win conditions are handled to remove any underlying issues
* Improvement: The main menu buttons are much closer now to look neater
* Improvement: Swapper swaps don't need to be disabled anymore, they automatically update to swapping the new targets
* Improvement: Decreased mod weight
* Improvement: Assassinated players will have buttons generate on them for the Retributionist
* Improvement: The default settings preset now auto updates
* Improvement: Arrow targets are now reflected on maps
* Critical Fix: Fixed being able to select targets through walls
* Bug Fix: Fixed the wiki not giving the correct results for alignments
* Bug Fix: Fixed string options occasionally freaking out
* Bug Fix: Fixed nameplates not being displayed properly
* Bug Fix: Fixed being able to call meetings when you can't
* Bug Fix: Fixed chaos drive messages being repeated
* Layer Fix: Fixed arrows not updating correctly
* Role Fix: Fixed Retributionist buttons not appearing on the game screen or disappearing when getting assassinated
* Role Fix: Fixed Sidekick being unable to kill
* Role Fix: Fixed weird/inconsistent role changing interactions for Thief, Amnesiac and Shifter
* Role Fix: Fixed Altruist and Necromancer revivals bugging out other players
* Role Fix: Fixed Promoted Godfather cooldowns not resetting
* Modifier Fix: Fixed Shy being assigned to Politicians when they cannot button
* Ability Fix: Fixed Swapper buttons not appearing on the game screen
* Revert: Reverted flashes back to the original Town Of Us style (but with still some modifications like in The Other Roles)
* Removed: Removed the test features that I forgot to remove in the previous release

## 0.1.0-dev1
* Buff: Altruist can now revive players multiple times and sacrifices themselves on the last revive
* Update: Updated Crowded to fix the double click issue
* Update: Updated the role info from the recent updates in the in-game wiki
* Improvement: Improved player targeting
* Improvement: Settings now open to the last tab you were on, and keybinds for page jumping also work in there
* Critical Fix: Fixed the Haunt button not working
* Visual Fix: Fixed Poisoner having 2 buttons
* Visual Fix: Fixed the sheer amount of ability buttons spawning (hopefully)
* Visual Fix: Fixed buttons not disappearing when a meeting is called
* Visual Fix: Fixed the spectate button looking a little cut off
* Bug Fix: Fixed Vitals immediately closing upon opening
* Bug Fix: Fixed staying zoomed out during a meeting
* Bug Fix: Fixed the issue with targets not being highlighted at the times they are supposed to be
* Bug Fix: Fixed settings looping incorrectly
* Bug Fix: Fixed the issue with friendly fire
* Objectifier Fix: Fixed Corrupted not ending the game when it is supposed to
* Modifier Fix: Fixed continuously walking when being fake killed as Volatile
* Ability Fix: Button Barry no longer bugs out a meeting for themselves
* Role + Ability Fix: Fixed not being able to guess Crusader (for Assassin and Guesser)
* Role Fix: Fixed Arsonist buttons not working
* Role Fix: Fixed footprints not disappearing after a meeting for Detectives and Retributionist-Detectives
* Role Fix: Fixed Rebel not being able to promote anyone
* Role Fix: Fixed Disguiser not being able to disguise players
* Role Fix: Fixed Syndicate roles having a kill button from the start
* Role Fix: Fixed Troll screwing with the end game upon dying
* Role Fix: Fixed Godfather-Janitors not dropping bodies when being warped/transported
* Removed: Time Lord, Time Master and Drunkard because they break the game often, they'll return when I find a way to fix that
* Removed: Removed the /setname chat command because it visually bugs out a lot (thanks to a certain group of people)

## 0.0.4-dev2
* Addition: Added a disconnect handler to hopefully reduce future errors
* Improvement: Added support for multiple Swappers swapping
* Visual Fix: Fixed Whisperer not being able to see how much someone is left to be converted for
* Bug Fix: Fixed a random log spam caused by players leaving
* Potential Fix: Lag spikes
* Role Fix: Fixed Medic-Retributionists not actually protecting anyone
* Role Fix: Fixed Guardian Angel having 2 buttons
* Role Fix: An attempt at fixing Retributionist and Swapper meeting buttons
* Role Fix: Fixed Politician-Rebels not having their votes refunded on assassinations

## 0.0.4-dev1
* Buff: Framer frames work on Vampire Hunters as well and framed Vigilantes can shoot anyone
* Buff: Coroner-Retributionists also get meeting info like Coroners do
* Buff: Diseased now applies to every cooldown for the rest of the round
* Nerf: Reporting bodies no longer spreads douses or infections (because they often break the game rather than be helpful)
* Nerf: Werewolf mauls can now be stopped if the target is on alert among other things
* Update: Added changes from v4.0.4 and v4.0.5 of ToU-R
* Change: Sheriff now sees flashes as indicator for guilt, rather than name changes
* Recode: The mod was recoded a lot, so you know what that means! more bugs! (kill me please)
* Improvement: Moved the status text from the intro screen to the too splash screen for better readability
* Improvement: Improved how buttons work...for like the 20th time but I promise it gets better
* Improvement: Made the mod a little more lightweight; fingers crossed it also fixes the issue of lag spikes
* Improvement: Improved spawn code for Revealer, Phantom, Ghoul and Banshee
* Improvement: Optimised how blackmails work
* Critical Fix: Fixed not being able to enter codes or names
* Visual Fix: Fixed player outlines appearing too thin
* Visual Fix: Fixed the issue with custom buttons not disappearing during meetings
* Visual Fix: Fixed the Use button having the Haunt sprite when dead
* Bug Fix: Fixed revived players still having their death reports being sent
* Bug Fix: Fixed players becoming Revealer, Banshee, Phantom or Ghouls after being revived
* Bug Fix: Fixed votes being calculated incorrectly
* Bug Fix: Fixed the end game screen showing the wrong role for players whose roles changed
* Bug Fix: Fixed the log spam because of the Debugger window
* Objectifier Fix: Fixed Allied sometimes breaking the game upon start
* Role Fix: Fixed Godfather being unable to promote Consorts
* Role Fix: Fixed Godfathers and Rebels being able to promote other Godfather, Rebels, Mafiosos and Sidekicks to...Mafioso or Sidekick
* Role Fix: Fixed Ambusher/Enforcer-Godfathers from being unable to use their abilities
* Role Fix: Fixed Bounty Hunter crashing the game on hunting their target
* Role Fix: Fixed Bounty Hunter cooldowns not resetting upon usage
* Role Fix: Fixed Bounty Hunter sometimes killing themselves
* Role Fix: Fixed Cannibal not winning properly
* Role Fix: Fixed Necromancer's resurrect sometimes crashing the game
* Role Fix: Fixed the issue with Glitch staying permanently mimicked

## 0.0.3-dev3
* Addition: All Syndicate roles now have Chaos Drive abilities
* Merge: Beamer has been merged into Warper
* Buff: Consort can roleblock a player from anywhere (to differentiate it from Escort)
* Buff: Godfather can now promote a Consort to eventually become the new Godfather
* Buff: Rebel can now promote a Politician to eventually become the new Rebel
* Buff: Retributionists can use the dead bodies as many times as they want and can also use Transporters and Escorts
* Nerf: Chameleon and Retributionist now have a limited number of uses for their swoop ability
* Nerf: Bomber now only detonates their latest bomb and the their Chaos Drive ability is to detonate all placed bombs
* Nerf: Syndicate (Killing) roles not longer get an extra kill button, their kill abilities just become more powerful
* Nerf: Retributionist does not know if a player is Crew and must attempt to use them to find out
* Nerf: The Chaos Drive is no longer global and is instead assigned to a random player within a specific order, the global Chaos Drive is instead an option
* Change: Concealer can now select a player to make them invisible and its chaos drive ability is its former ability
* Change: Shapeshifter can now select 2 players to swap appearances and its chaos drive ability is its former ability
* Change: Poisoner has been moved into the Syndicate (Killing) alignment
* Improvement: Improved how Transporter and Beamer buttons work
* Improvement: Moved the MCI keybinds into a tiny debug menu of their own (based off of Reactor Debugger code)
* Improvement: Roles with shapeshifter menus can deselect players by pressing backspace
* Improvement: Game announcements are heavily improved on
* Improvement: Godfather and Rebel are now optimised and rewritten for less bugs
* Improvement: Lobby size has been moved from a chat command to an actual setting
* Improvement: Improved how conversions work to fix the occasional lag spike
* Visual Fix: Fixed the issue where the Use button would appear to be deep fried
* Visual Fix: Fixed the issue with revived players being able to see the spectate button
* Bug Fix: Fixed Retributionist arrows sometimes popping up in lobby
* Bug Fix: Potential fix for roles not spawning correctly on lower player counts
* Bug Fix: Fixed being able to zoom out while in a meeting
* Bug Fix: Fixed the issue with /setname not letting you change your name properly
* Bug Fix: Fixed games sometimes crashing on end game
* Bug Fix: Fixed the issue with multiple Overlord and Chaos Drive related messages being sent
* Bug Fix: Fixed the issue with votes being doubled
* Bug Fix: Fixed being able to whisper with alive players
* Role Fix: Retributionist ability use limits actually work this time
* Modifier Fix: Fixed Shy sometimes being able to button
* Role Fix: Fixed the issue where Poisoner would occasionally directly kill their target
* Role Fix: Prevented Jackal from spawning on lower player counts to prevent errors
* Role Fix: Fixed Jackal not spawning with recruits
* Role Fix: Fixed Framer framing players not registering for others
* Removed: Gorgon because of the countless bugs it has
* Removed: Custom Airship spawns because they break the game
* Temporary Removal: Sound effects have been temporarily removed, they'll make a return when there's a sound for everything

## 0.0.3-dev2
* Critical Fix: Fixed the issue where the game would crash when someone was ejected

## 0.0.3-dev1
* Changes: Forgot to do a couple of things

## 0.0.3-dev0
* New Role: Politician [Syndicate (Power)]
* New Role: Enforcer [Intruder (Killing)]
* Merge: Agent has been merged into Operative, yet another soldier down :saluting_face:
* Update: Updated the presets
* Improvement: Task lists are finally finished
* Improvement: Improved how certain functions work and are called
* Improvement: Winning Guessers can now guess anyone after guessing their target's role
* Bug Fix: Fixed the issue where an Amnesiac/Thief/Shifter changing roles reset everyone's cooldowns
* Bug Fix: Fixed where bots would spawn in a public lobby after turning on persistence for robots in a local lobby
* Bug Fix: Fixed the occasional log spam when assassinating which leads to lag spikes
* Bug Fix: Fixed incorrect Torch assignment
* Role Fix: Fixed the issue where shapeshift morphed multiple players into the same player
* Role Fix: Fixed the issue where an assassinated player who is also blackmailed by the Godfather-Blackmailer would bug out
* Role Fix: Fixed the issue with Murderer being unable to kill
* Temporary Removal: Removed the second Spectate button till I figure out why you can't haunt

## 0.0.2-dev8.75
* Critical Fix: Fixed the issue of the mod not being recognised by BepInEx

## 0.0.2-dev8.5
* Removed: Removed a couple things I forgot to

## 0.0.2-dev8
* Merge: Janitor and Undertaker were merged because Undertaker was a bit weak, farewell Undertaker, you will be remembered soldier :saluting_face:
* Update: Updated the mod to v2023.3.28
* Changes: Made minor changes to how emergency buttons can be called (credits to @whichtwix)
* Changes: Transporter, Beamer and Glitch had minor changes on how their buttons work
* Improvement: Reworked layer gen *again* to squash more bugs (and hopefully not create new ones)
* Improvement: Improved RPC handling between players
* Improvement: Migrated to using the vanilla Shapeshifter menu over chats for menu usage (thanks to @Zeo666 from All The Roles for help)
* Improvement: Improved how roleblocks work internally by a bit
* Improvement: Minor improvements to Amnesiac/Shifter/Thief interactions
* Visual Fix: Fixed the issue where hidden player layers would still sometimes show up for players
* Bug Fix: Fixed Button Barry cooldown not setting correctly if they don't have an Objectifier
* Bug Fix: Fixed the issue with  and odd number of Lovers or Rivals spawning in
* Bug Fix: Potential fix for ability buttons sometimes disabling with comms being turned on
* Bug Fix: Potential fix for null errors regarding player layers
* Role Fix: Fixed buttons not disappearing when changing roles
* Role Fix: Potential fix for Godfather and Janitor being unable to move when dragging bodies

## 0.0.2-dev7
* Addition: Some Lore
* Addition: Added framework for translations, feel free to let me know when you want to add a language
* Addition: 1 new nameplate
* Code Change: Chat commands have been optimised
* Code Change: The code was reorganised for better functionality
* Improvement: The in-game wiki is now complete
* Improvement: Improved how game cooldowns work by a bit (with lesser lag hopefully)
* Improvement: Flashes were changed to include text and work like The Other Roles flashes
* Improvement: Optimised spawn code for Revealers, Phantoms, Ghouls and Banshees
* Bug Fix: Fixed the win screens not showing up properly
* Visual Fix: Fixed body outlines not disappearing if they are no longer the main target for roles who interact with dead bodies
* Visual Fix: Fixed outros sometimes not loading correctly
* Modifier Fix: Stopped giving Shy to someone with the Button Barry ability
* Modifier Fix: Fixed the issue where the game nulls out if you kill a Diseased as a Werewolf or Vigilante
* Ability Fix: Stopped giving Button Barry to someone who cannot button
* Ability Fix: Stopped giving Torch to Neutrals or Neutral Killers when their respective lights settings are off
* Role Fix: Fixed Revealers, Phantoms, Ghouls and Banshees sometimes not being able to leave vents

## 0.0.2-dev6
* Critical Fix: Fixed buttons not working
* Code Change: Changed how outros work

## 0.0.2-dev5
* Changes: Information now passes from one to another when an Amnesiac, Shifter or Thief changes roles
* Code Change: The code was optimised again for better functionality (this means there might be new bugs :cri:)
* Critical Fix: Fixed the issue where you could keep clicking the button and it would perform its function, regardless of cooldown
* Bug Fix: There were a lot of misc bug fixes, most annoying errors should be gone
* Role Fix: Fixed the Glitch's mimic list not closing when they start mimicking
* Role Fix: Fixed players crusaded by a Rebel-Crusader not killing upon interacting

## 0.0.2-dev4
* Addition: Added a zooming button for dead players
* Code Change: Changed how games end to squash bugs; past, present and future
* Critical Fix: Fixed the the issue with turned Traitors and Fanatics not letting the game end
* Critical Fix: Fixed games not ending correctly again
* Role Fix: Fixed Juggernaut not being able to bypass protections after getting a certain number of kills
* Role Fix: Clamped Juggernaut kill cooldown so that it does not become too op

## 0.0.2-dev3
* New Role: Ambusher [Intruder (Killing)]
* New Role: Crusader [Syndicate (Killing)]
* New Role: Ghoul [Intruder (Utility)]
* New Role: Beamer [Syndicate (Support)]
* New Role: Banshee [Syndicate (Utility)]
* New Role: Betrayer [Neutral (Proselyte)]
* Addition: New keybind settings
* Addition: Added a proper in-game wiki that can be accessed from /[type]info chat commands (WIP)
* Addition: Added setting pages for easier browsing while in lobby
* Addition: Added a semi functioning profanity filter to the /setname chat command
* Update: Merged features from v4.0.3 of Town Of Us
* Changes: Guardian Angel turned Survivor will have the same number of vests as the number of protects they had as Guardian Angels
* Critical Fix: Fixed Crew roles not spawning under certain conditions
* Visual Fix: All buttons now have consistent fonts
* Visual Fix: Fixed the Report button lighting up incorrectly
* Visual Fix: Potential fix for color flashes preventing reactor/oxygen flashes from showing up
* Bug Fix: Fixed Button Barry being unable to spawn
* Bug Fix: Fixed Neutral Killing roles from not being able to win properly, nor their proper win screens showing up
* Bug Fix: Fixed sound effects not working the way they were supposed to, now some roles have an intro sound
* Bug Fix: Fixed dynamic lobbies not allowing you to set the lobby max or min to 127 and 1 respectively
* Role Fix: Fixed Executioner being unable to doom players
* Role Fix: Fixed Glitch being unable to mimic players
* Role Fix: Fixed Arsonist breaking the game
* Role Fix: Fixed Transporter's button not lighting up or working properly
* Role Fix: Fixed Guardian Angels randomly bugging out
* Role Fix: Fixed winning Neutrals becoming Phantom when they are a dead neutral
* Role Fix: Fixed the limits on Necromancer not decreasing properly
* Role Fix: Fixed Godfather-Undertaker being unable to drag bodies
* Role Fix: Fixed Revealer and Phantom being unable to leave vents
* Role Fix: Fixed Phantom and Revealer clicking themselves into losing
* Role Fix: Fixed Guesser interactions with other meeting-based roles/abilities
* Role Fix: Fixed Revealer not being able to reveal players upon finishing their tasks
* Role Fix: Fixed Rebel-Poisoner from not being able to poison players
* Removed: Vanilla setting tabs since their options have been moved into custom settings
* Removed: BepInEx updater because...just no

## 0.0.2-dev2
* Update: Updated to v2023.2.28
* Addition: New colors
* Addition: Better sabotages
* Addition: Some more settings for game customisation
* Addition: Version control: Having the wrong/modified versions of the mod compared to the host's will boot you out of the lobby
* Improvement: Role buttons are now dynamic, meaning they appear and disappear based on certain actions
* Improvement: Camouflages are now a little more fun now
* Improvement: Ability uses now appear a little differently than how they used to originally
* Merge: Torch ability has been fused with Lighter (mainly because I couldn't get Imp vision affected by lights to work)
* Nerf: Retributionist can only use a dead player once
* Critical Fix: Fixed Killing Only crashing the game for the host and nulling everyone else's roles
* Critical Fix: Fixed All Any nulling roles when not a single role is turned on
* Critical Fix: Fixed Modifiers not spawning in Classic or Custom mode
* Critical Fix: Roleblocks actually work now!
* Critical Fix: Fixed Intruder roles sometimes killing their targets upon using their abilities
* Vanilla Fix: Fixed Report button being visible in lobby
* Visual Fix: Fixed footprints sometimes being stupidly small
* Visual Fix: Corrected some more color names
* Visual Fix: Fixed haunting players not showing their objectifier symbols as being colored
* Visual Fix: Fixed kill buttons not having text
* Visual Fix: Fixed all nks winning not having a win screen
* Visual Fix: Fixed Poisoner and Gorgon buttons being in the centre of the screen rather than the side
* Role Fix: Fixed Bounty Hunter winning regardless of who they kill and then proceeding to be able to kill with no cooldown
* Role Fix: Fixed Retributionist being unable to use a Mystic or Seer
* Role Fix: Fixed Bomber placing bomb not resetting the detonate button with the linked cooldown setting being on
* Role Fix: Fixed Retributionist unable to interact sometimes
* Role Fix: Fixed Engineer and Retributionist-Engineer unable to fix sabotages on Skeld
* Role Fix: Fixed Time Master's time freeze not stopping
* Role Fix: Fixed Drunkard's invert controls staying inverted forever
* Role Fix: Fixed Time Master and Drunkard lag spiking the game when their abilities are active
* Role Fix: Fixed Teleporter clipping through walls if they place their teleport points just right
* Role Fix: Fixed Godfather and Rebel not being able to promote fellow team mates
* Role Fix: Attempt no. 23 in fixing Glitch, here's to hoping it works
* Objectifier Fix: Fixed Amnesiac/Thief Taskmaster turned Intruder/Syndicate being unable to do tasks to win
* Objectifier Fix: Fixed the bug where alive Overlords did not win together
* Objectifier Fix: Fixed Lovers and Rivals nulling when spawning in
* Objectifier Fix: Fixed Traitor, Fanatic and Allied not winning with their selected factions
* Code Change: Redid layer generation yet again to squash any hidden bugs + optimisation
* Code Change: Player HUDs were redone again
* Code Change: Disguiser, Morphling, Teleporter and Undertaker were recoded a little
* Code Change: MCI was changed up a bit, the controls are redone and for some reason I'm yet to post controls smh
* Removed: Retributionist can no longer use a Time Lord because of the countless bugs it creates

## 0.0.1-dev19
* Addition: New 'Default' preset for those who want to reset their settings to default
* Addition: New 'Vanilla' gamemode, no idea why I added it so just roll with it
* Addition: Added LevelImpostor compatibility
* Improvement: Settings now loop (for example if the setting allows for the range 1 to 10, moving beyond 10 will result in the setting becoming 1)
* Changes: None of the Neutral (Evil) roles end the game anymore, instead making them win brings about a penalty to players
* Critical Fix: Another attempt at fixing games not ending properly
* Critical Fix: MCI works now (albeit with some bugs of its own)! Controls will be coming later so until then, just press random buttons
* Bug Fix: Presets can now be loaded properly
* Bug Fix: Fixed changelogs appearing as "Fetching..." always
* Bug Fix: Fixed the Corrupted kill button not lighting up properly
* Bug Fix: Fixed the Speci vent not having the proper vent connections
* Visual Fix: Fixed Detective footprints being absolutely huge
* Role Fix: Fixed Retributionist mediate button not showing up
* Role Fix: Fixed Poisoner returning an Intruder win rather than a Syndicate one
* Removal: Removed the 'Footprint Size' settings because it's kind of useless

## 0.0.1-dev18
* New Ability: Ninja
* Addition: Chaos drive abilities! Earlier it only added a kill button but now the Syndicate also has buffed abilities (only some roles have it as of right now)
* Addition: Added an announcements and updates button for those who are too lazy to check the changelogs
* Buff: Coroner can now autopsy dead bodies and compare them to players to find the killers
* Changes: Seer now turns into Sheriff if all players whose roles can change/have changed are dead
* Changes: The Main Menu was changed a bit
* Improvement: Better task lists
* Improvement: All the non-role layer details are finally complete
* Improvement: Removed the "Sabotage and kill everyone" text that all Intruders have (to make way for the new task lists)
* Bug Fix: Fixed the report button not showing for some reason
* Bug Fix: Fixed Modifiers, Objectifiers and Abilities from sometimes not spawning
* Bug Fix: Fixed Shy being assigned to roles who cannot button (like Mayor with the Mayor Button settings turned off)
* Visual Fix: Fixed Janitor's clean button incorrectly lighting up
* Visual Fix: Fixed the good recruit not showing up on your screen if you are the Serial Killer recruit
* Objectifier Fix: Fixed Allied not winning with and displaying their decided faction
* Objectifier Fix: Fixed Fanatic not changing factions properly
* Role Fix: Fixed Bounty Hunter not being able to check for targets
* Role Fix: Fixed Vampire Hunter not killing an Undead interactor

## 0.0.1-dev18.5
* Critical Fix: Fixed games not ending correctly (hopefully)

## 0.0.1-dev17
* Addition: Custom nameplates and visors
* Addition: New 'Casual' preset
* Addition: You minimap now reflects the color of your role
* Addition: Polus Reactor countdown can be changed now
* Improvement: The end game screen shows your role under your name if you win
* Internal: The code received yet another restructuring
* Internal: The code for custom hats and role names was changed
* Changes: Some buttons have their art now
* Bug Fix: Fixed Seer not spawning when Godfather and Plaguebearer are on
* Bug Fix: Fixed Seer not flashing when someone's role changes
* Bug Fix: Fixed Revealers and Phantoms being unable to leave vents (WIP)
* Bug Fix: Fixed Plaguebearer turning Pestilence not appearing on the end game summary
* Bug Fix: Fixed Indomitable messing with role gen
* Bug Fix: Fixed Inspector not being able to use their buttons
* Visual Fix: Fixed Turquoise and Lilac having the wrong names
* Visual Fix: Fixed role names not appearing under people's names if they are not the player themselves
* Role Fix: Another attempt at unglitching Glitch

## 0.0.1-dev16
* Addition: Added dynamic lobby size changing
* Role Fix: Time Lord and Retributionist-Time Lord getting stuck when rewinding
* Role Fix: Bounty Hunter, Guesser and Actor hints not being sent
* Bug Fix: Fixed Time Lord and Retributionist-Time Lord rewind not reviving those who were poisoned by the Rebel-Poisoner
* Bug Fix: Fixed being able to whisper to dead players and dead players being able to whisper to the living
* Bug Fix: Fixed Ruthless messing with role gen
* Bug Fix: Conceal not working
* Visual Fix: Changed Necromancer's color because it was too similar to Impostor Red
* Buff: Blackmailer and dead players can read whispers now (both of which are togglable)
* Changes: Changed how do the Undead work
* Changes: Changed the appearance of footprints
* Update: Updated CrowdedMod code
* Removed: Dampyr and Vampire

## 0.0.1-dev15
* Addition: Preset settings (WIP)
* Addition: Custom intro screen sounds (WIP)
* Addition: Whispering system
* Role Fix: Fixed the issue with Bomber count messing with role gen
* Role Fix: Fixed Bounty Hunter not winning
* Visual Fix: Fixed Chameleon not appearing semi-invisible for themselves

## 0.0.1-dev14
* Bug Fix: Fixed some more cooldown issues (jeez they are one too many)
* Bug Fix: Bomber now works!
* Role Fix: Fixed Necromancer not being able to kill
* Role Fix: Fixed the uses count on the Necromancer's buttons
* Role Fix: Fixed Necromancer's settings being misplaced

## 0.0.1-dev13.5
* Bug Fix: Fixed some cooldowns

## 0.0.1-dev13
* New Roles, Modifiers and Abilities!
* Introducing Objectifiers! They are essentially secondary roles for you!
* New Faction: The Syndicate! Can you survive the chaos they bring?
* New Subfactions: Undead, Cabal, Reanimated and Sect! Stop them from over taking the mission!
* New Features! Chat scrolling, chat commands and more!
* Reworks, renames, buffs and nerfs! A lot of roles are different from the base mod, can you guess which ones were which?
* New Settings with room for even more customisation!
* New Mode: Custom! Allow multiple of the same roles to spawn, all at your discretion!
* Modifiers, Abilities and Objectifiers can now also spawn in Killing Only mode!
* New Game Modifiers! Spice up your game with settings that can drastically change the outcome of a game!
* (Most) Vanilla settings have been integrated into the Custom Settings!
* All Any is now truly All Any!
* Brought back old and forgotten features from previous versions!
* Improved features like better end game summaries!
* Improved the win conditions of a lot of roles!
* More QoL features!
* A lot of internal code changes for smoother (and hopefully less buggy) game experiences!