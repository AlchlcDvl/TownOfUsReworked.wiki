<img align="right" width="" height="200" src="https://github.com/AlchlcDvl/TownOfUsReworked/blob/master/Images/Crew.png">

Each member has a special ability which determines who’s who and can help weed out the evils. The main theme of this faction is deduction and goodwill. This faction is an uninformed majority meaning they make up most of the players and don't who the other members are. The Crew can do tasks which act like a timer for non-Crew.

<br>

**Crew Settings**

| Name | Description | Type | Default |
|------|-------------|------|---------|
| Common Tasks | How many common tasks must be assigned | Number | 2 |
| Long Tasks | How many long tasks must be assigned | Number | 1 |
| Short Tasks | How many short tasks must be assigned | Number | 4 |
| Crew Ghost Tasks Count To Win | Dictates whether dead Crew should finish their tasks or not to achieve a task win | Toggle | True |

## Altruist

<img align="right" width="" height="200" src="https://github.com/AlchlcDvl/TownOfUsReworked/blob/master/Images/Altruist.png">

**Alignment**: Crew (Protective)

**Origin**: Town Of Us, based off of the original Retributionist in Town Of Salem

**Revive**: The Altruist can revive dead players. This, however, takes time. If the revive is interrupted by a meeting, the player will not be revived, however the Altruist will not be refunded their revive attempt. When a player is revived, all evil players will be notified of the revival and will have an arrow pointing towards the revived player. If set to do so, the Altruist will sacrifice themselves on the end of their last revive. If the revived player has a [Lover](https://github.com/AlchlcDvl/TownOfUsReworked/wiki/Dispositions#lovers) and both lovers die together, that Lover is also revived.

**Game Options**

| Name | Description | Type | Default |
|------|-------------|------|---------|
| Target's Body Disappears On Beginning Of Revive | Whether the reviving body disappears upon start of the revival | Toggle | False |
| Sacrifice On Last Revive | Whether the Altruist dies after having completed their last revival | Toggle | True |

## Bastion

<img align="right" width="" height="200" src="https://github.com/AlchlcDvl/TownOfUsReworked/blob/master/Images/Bastion.png">

**Alignment**: Crew (Killing)

**Origin**: Town Of Host: The Other Roles

**Attack**: Powerful

**Bomb**: The Bastion can place bombs in vents. Anyone who tries to interact with the bombed vent will be attacked.

**Game Options**

| Name | Description | Type | Default |
|------|-------------|------|---------|
| Bombs Are Removed Upon Kills | Toggles whether the bombs in vents are permanent or not. If not, they disappear after killing someone | Toggle | True |

## Chameleon

<img align="right" width="" height="200" src="https://github.com/AlchlcDvl/TownOfUsReworked/blob/master/Images/Chameleon.png">

**Alignment**: Crew (Support)

**Origin**: Town Of Us

The Chameleon can go invisible to stalk players and see what they do when no one is around.

<br>

## Coroner

<img align="right" width="" height="200" src="https://github.com/AlchlcDvl/TownOfUsReworked/blob/master/Images/Coroner.png">

**Alignment**: Crew (Investigative)

The Coroner gets an alert when someone dies and gets an arrow pointing in the direction of the body. They can autopsy bodies to get some information on the killer. The Coroner can then compare that information with players to see if they killed the body or not. They also gets body reports from the bodies they report. The report will include the cause and time of death, the body's faction/role, the killer's faction/role and the killer's name; all of which depend on the settings. The Coroner will not get any information if they report a body when blinded by a Grenadier and framed players will always appear to be the killer.

**Game Options**

| Name | Description | Type | Default |
|------|-------------|------|---------|
| Dead Body Arrow Duration | The duration of the arrows pointing to the bodies | Time | 0.1s |
| Coroner Gets Roles | This dictates whether the Coroner gets the killer's and body's role, otherwise only their factions are revealed | Toggle | False |
| Coroner Gets Killer's Name | This dictates whether the Coroner gets the killer's name from the report | Toggle | False |
| ┗ Coroner Gets Killer's Name Under | This dictates how recent must a body be for the Coroner to get the killer's name | Time | 1s |

## Crewmate

<img align="right" width="" height="200" src="https://github.com/AlchlcDvl/TownOfUsReworked/blob/master/Images/Crewmate.png">

**Alignment**: Crew (Utility)

**Origin**: Among Us

Just a plain Crew with no abilities and only spawns if all the other roles are taken or set to spawn in Custom mode.

<br>

## Detective

<img align="right" width="" height="200" src="https://github.com/AlchlcDvl/TownOfUsReworked/blob/master/Images/Detective.png">

**Alignment**: Crew (Investigative)

**Origin**: Town Of Us, formed from the fusion of Investigator and Detective and removing body reports

The Detective can examine other players for bloody hands and footprints. If the examined player has killed recently, the Detective will be alerted about it. Once examined, the player's footprints will be visible to the Detective. Framed players will always appear to have bloody hands.

**Game Options**

| Name | Description | Type | Default |
|------|-------------|------|---------|
| Bloody Hands Duration | How long players remain bloody after a kill | Time | 10s |
| Footprint Interval | The time interval between two footprints | Time | 0.15s |
| Footprint Duration | The amount of time that the footprint stays on the ground for | Time | 10s |
| Anonymous Footprint | When enabled, all footprints are grey instead of the player's colors | String | Only When Camouflaged |

## Dictator

<img align="right" width="" height="200" src="https://github.com/AlchlcDvl/TownOfUsReworked/blob/master/Images/Dictator.png">

**Alignment**: Crew (Sovereign)

**Origin**: Better TOS Marshall

The Dictator has the ability to call tribunals. Upon calling the first tribunal, the Dictator is revealed to all players and any and all existing shields and traps will be broken. After calling a tribunal, during the next meeting, the Dictator can choose to eject one additional person alongside the one voted to be ejected. If the chosen person is a faithful crew, the Dictator commits suicide after the meeting is over. A revealed Dictator cannot be protected, but can be revived.

**Game Options**

| Name | Description | Type | Default |
|------|-------------|------|---------|
| Dictator Cannot Reveal Round One | Self descriptive | Toggle | True |
| Dictator Can Dictate After Voting | Self descriptive | Toggle | True |
| Dictator Can Button | Whether the Dictator can call a meeting | Toggle | True |

## Engineer

<img align="right" width="" height="200" src="https://github.com/AlchlcDvl/TownOfUsReworked/blob/master/Images/Engineer.png">

**Alignment**: Crew (Support)

**Origin**: Town Of Us

The Engineer can fix sabotages from anywhere on the map and use vents to get across the map easily.

<br>

## Escort

<img align="right" width="" height="200" src="https://github.com/AlchlcDvl/TownOfUsReworked/blob/master/Images/Escort.png">

**Alignment**: Crew (Support)

**Origin**: Town Of Salem

The Escort can roleblock players and prevent them from doing anything for a short while. Roleblocking a Serial Killer in blood lust mode will cause the Serial Killer to attack the Escort.

## Mayor

<img align="right" width="" height="200" src="https://github.com/AlchlcDvl/TownOfUsReworked/blob/master/Images/Mayor.png">

**Alignment**: Crew (Sovereign)

**Origin**: Town Of Salem

The Mayor can reveal themselves as the Mayor to other players. Upon doing so, the value of their vote increases and any and all existing shields and traps will be broken. A revealed Mayor cannot be protected, but can be revived.

**Game Options**

| Name | Description | Type | Default |
|------|-------------|------|---------|
| Mayor Votes Count As | The additional number of votes that are added to the Mayor's vote | Number | 2 |
| Mayor Cannot Reveal Round One | Self descriptive | Toggle | True |
| Mayor Can Button | Whether the Mayor can call a meeting | Toggle | True |

## Medic

<img align="right" width="" height="200" src="https://github.com/AlchlcDvl/TownOfUsReworked/blob/master/Images/Medic.png">

**Alignment**: Crew (Protective)

**Origin**: Town Of Us

The Medic can give any player a shield that will grant them Powerful defense. The Medic can choose who they give thier shield to, and can take their shield back if needed. Shielded players have a green ✚ next to their names.

**Game Options**

| Name | Description | Type | Default |
|------|-------------|------|---------|
| Show Shielded Player | Who should be able to see who is Shielded | String | Self |
| Who Gets Murder Attempt Indicator | Who will receive an indicator when someone tries to Kill them | String | Medic |
| Shield Breaks On Murder Attempt | Whether the Shield breaks when someone attempts to Kill them | Toggle | True |

## Medium

<img align="right" width="" height="200" src="https://github.com/AlchlcDvl/TownOfUsReworked/blob/master/Images/Medium.png">

**Alignment**: Crew (Investigative)

**Origin**: Town Of Us

The Medium can mediate to be able to see ghosts. If the Medium uses this ability, the Medium and the dead player will be able to see each other and communicate with actions from beyond the grave!

**Game Options**

| Name | Description | Type | Default |
|------|-------------|------|---------|
| Reveal Appearance Of Mediate Target | Whether the Ghosts will show as themselves, or camouflaged | Toggle | True |
| Reveal The Medium To The Mediate Target | Whether certain ghosts can see that the Medium is the Medium | String | No |
| Who Is Revealed With Mediate | Which players are revealed to the Medium | String | Oldest Dead |

## Monarch

<img align="right" width="" height="200" src="https://github.com/AlchlcDvl/TownOfUsReworked/blob/master/Images/Monarch.png">

**Alignment**: Crew (Sovereign)

**Origin**: Traitors In Salem King/Town Of Salem 2 Monarch

**Defense**: Basic with an alive Knight

The Monarch can appoint players as knights. When the next meeting is called, all knighted players will be announced. Knighted players will have the value of their votes increased. For as long as a Knight is alive, the Monarch gets basic defense. Knighted players have a pinkish red κ next to their names. The Monarch is alerted when a knight dies.

**Game Options**

| Name | Description | Type | Default |
|------|-------------|------|---------|
| Monarch Cannot Knight Round One | Self descriptive | Toggle | True |
| Knighted Votes Count As | The additional number of votes that are added to a knighted player's vote | Number | 1 |
| Monarch Can Button | Whether the Monarch can call a meeting | Toggle | True |
| Knights Can Button | Whether knighted players can call a meeting | Toggle | True |

## Mystic

<img align="right" width="" height="200" src="https://github.com/AlchlcDvl/TownOfUsReworked/blob/master/Images/Mystic.png">

**Alignment**: Crew (Auditor)

The Mystic can only spawn when there is at least one Neutral (Neophyte) role present in the game. Whenever someone's subfaction is changed, the Mystic will be alerted about it. The Mystic can also investigate players to see if their subfactions have been changed. If the target belongs to a subfaction, or that the target's subfaction is different from the Mystic's (in the case of a converted Mystic), the Mystic's screen will flash red, otherwise it will flash green. It will not, however, work on the Neutral (Neophyte) roles themselves so even people who flashed green might still be evil. Once all subfactions are dead, the Mystic becomes a Seer. Framed players will appear to have their subfactions changed.

## Operative

<img align="right" width="" height="200" src="https://github.com/AlchlcDvl/TownOfUsReworked/blob/master/Images/Operative.png">

**Alignment**: Crew (Investigative)

**Origin**: Town Of Us, formed from the fusion of Town Of Us Spy and Trapper

The Operative can place bugs around the map. When players enter the range of the bug and stay within it for a certain amount of time, they trigger it. In the following meeting, all players who triggered a bug will have their role displayed to the Operative. However, this is done so in a random order, not stating who entered the bug, nor what role a specific player is. The Operative also gains more information when on Admin Table and on Vitals. On Admin Table, the Operative can see the colors of every person on the map. When on Vitals, the Operative is shown how long someone has been dead for.

**Game Options**

| Name | Description | Type | Default |
|------|-------------|------|---------|
| Min Amount Of Time Required For Bug To Trigger | How long a player must stay in the bug for it to trigger | Time | 0s |
| Bugs Are Removed Each Round | Whether the Operative's bugs are removed after each meeting | Toggle | True |
| Bug Range | The size of each trap | Factor | 0.25x |
| Number Of Roles Required To Trigger Bug | The number of players that must enter the bug for it to be triggered | Number | 1 |
| Who Sees Dead Bodies On Admin | Which players see dead bodies on the admin map | String | Nobody |
| Operative Gets Precise Information | Whether the information from the Operative's bugs are more accurate and precise | Toggle | False |

## Retributionist

<img align="right" width="" height="200" src="https://github.com/AlchlcDvl/TownOfUsReworked/blob/master/Images/Retributionist.png">

**Alignment**: Crew (Support)

**Origin**: Town Of Us Imitator

The Retributionist can mimic dead crewmates. During meetings, the Retributionist can select who they are going to mimic for the following round from the dead. It should be noted the Retributionist can not use all Crew roles and cannot use any Non-Crew role. The cooldowns, limits and everything will be set by the settings for their respective roles.

**Game Options**

| Name | Description | Type | Default |
|------|-------------|------|---------|
| Retributionist Can Mimic After Voting | Self descriptive | Toggle | True |

## Revealer

<img align="right" width="" height="200" src="https://github.com/AlchlcDvl/TownOfUsReworked/blob/master/Images/Revealer.png">

**Alignment**: Crew (Utility)

**Origin**: Town Of Us Haunter

The Revealer is a dead Crew. Upon finishing all their tasks, the evils, and possibly their roles, will be revealed to all other alive Crew. However, if the Revealer is clicked they lose their ability to reveal evils and are once again a normal ghost.

**Game Options**

| Name | Description | Type | Default |
|------|-------------|------|---------|
| When Can Revealer Be Clicked | The amount of tasks remaining when the Revealer can be clicked | Number | 5 |
| Tasks Remaining When Revealed | The amount of tasks remaining when evils are alerted that the Revealer is nearly finished | Number | 1 |
| Revealer Reveals Neutrals | Whether the Revealer also reveals neutral roles | Toggle | False |
| Revealer Reveals Crew | Whether the Revealer also Reveals crew roles | Toggle | False |
| Revealer Reveals Exact Roles | Whether the Revealer also Reveals all roles | Toggle | False |
| Who Can Click Revealer | Which players can click the Revealer | String | All |

## Seer

<img align="right" width="" height="200" src="https://github.com/AlchlcDvl/TownOfUsReworked/blob/master/Images/Seer.png">

**Alignment**: Crew (Investigative)

The Seer only spawns if there are roles capable of changing their initial roles or if there's a [Traitor](#traitor) or [Fanatic](#fanatic) in the game. The Seer can investigate players to see if their role is different from what they started out as. If a player's role has changed, the Seer's screen will flash red, otherwise it will flash green. If all players capable of changing or have changed their initial roles are dead, the Seer becomes a Sheriff. Framed players will appear to have their role changed.

## Sheriff

<img align="right" width="" height="200" src="https://github.com/AlchlcDvl/TownOfUsReworked/blob/master/Images/Sheriff.png">

**Alignment**: Crew (Investigative)

**Origin**: Town Of Us Seer

The Sheriff can reveal the alliance of other players. Based on settings, the Sheriff can find out whether a player is Good or Evil. The Sheriff's screen will flash green or red depending on the results and settings. Framed players will appear to be evil. Promoted Godfathers and Rebels will not appear to be evil.

**Game Options**

| Name | Description | Type | Default |
|------|-------------|------|---------|
| Neutral Evils Show Up As Evil | Neutral Evil roles show up as Red | Toggle | False |
| Neutral Killing Show Up As Evil | Neutral Killing roles show up as Red | Toggle | False |

## Shifter

<img align="right" width="" height="200" src="https://github.com/AlchlcDvl/TownOfUsReworked/blob/master/Images/Shifter.png">

**Alignment**: Crew (Support)

**Origin**: Town Of Us

The Shifter can swap roles with someone, as long as they are a valid Crew. If the shift is unsuccessful or the target is framed, the Shifter dies.

**Game Options**

| Name | Description | Type | Default |
|------|-------------|------|---------|
| Shifted Becomes | Dictates what the shift target becomes after getting shifted | String | Shifter |

## Tracker

<img align="right" width="" height="200" src="https://github.com/AlchlcDvl/TownOfUsReworked/blob/master/Images/Tracker.png">

**Alignment**: Crew (Investigative)

**Origin**: Town Of Us + The Other Roles

The Tracker can track others during a round. Once they track someone, an arrow is continuously pointing to them, which updates in set intervals.

**Game Options**

| Name | Description | Type | Default |
|------|-------------|------|---------|
| Tracker Arrows Reset Each Round | Whether Tracker Arrows are removed after each meeting | Toggle | False |
| Arrow Update Interval | The time it takes for the arrow to update to the new location of the tracked player | Time | 5s |

## Transporter

<img align="right" width="" height="200" src="https://github.com/AlchlcDvl/TownOfUsReworked/blob/master/Images/Transporter.png">

**Alignment**: Crew (Support)

**Origin**: Town Of Salem

The Transporter can swap the locations of two players at will. Being transported plays an animation that's visible to all players and renderers the targets immobile for the duration of the transportation. During the transportation, they can be targeted by anyone, even those of their own team. This means that the Transporter is capable of making evils on the same team attack each other.

**Game Options**

| Name | Description | Type | Default |
|------|-------------|------|---------|
| Transporter Can Transport Themselves | Self descriptive | Toggle | False |

## Trapper

<img align="right" width="" height="200" src="https://github.com/AlchlcDvl/TownOfUsReworked/blob/master/Images/Trapper.png">

**Alignment**: Crew (Protective)

**Origin**: Town Of Salem

**Attack**: Powerful

The Trapper can build traps and place them on other players. These traps will either register an interacter's role, or attack an attacker. At the start of the next meeting, the Trapper is told whether they attacked someone or not. If not, the Trapper gets a list of roles that interacted with the trapped targets in a random order. Trapped players have a pink ∮ next to their names.

## Vampire Hunter

<img align="right" width="" height="200" src="https://github.com/AlchlcDvl/TownOfUsReworked/blob/master/Images/VampireHunter.png">

**Alignment**: Crew (Auditor)

**Origin**: Town Of Salem

**Attack**: Unstoppable against Undead only

**Defense**: Invincible against Undead only

The Vampire Hunter only spawns if there are Undead in the game. They can check players to see if they are an Undead. When the Vampire Hunter finds them, the target is killed. Otherwise they only interact and nothing else happens. When all Undead are dead, the Vampire Hunter turns into a Vigilante with one bullet. Interacting with a Vampire Hunter as an Undead will force the Vampire Hunter to attack you. Framed players will behave like an Undead to the Vampire Hunter. The Vampire Hunter knows if they target they actually killed is an Undead or not.

## Veteran

<img align="right" width="" height="200" src="https://github.com/AlchlcDvl/TownOfUsReworked/blob/master/Images/Veteran.png">

**Alignment**: Crew (Killing)

**Origin**: Town Of Salem

**Attack**: Powerful when on alert

**Defense**: Basic when on alert

The Veteran can go on alert. Anyone who interacts with a Veteran on alert will be killed by the Veteran in question.

## Vigilante

<img align="right" width="" height="200" src="https://github.com/AlchlcDvl/TownOfUsReworked/blob/master/Images/Vigilante.png">

**Alignment**: Crew (Killing)

**Origin**: Town Of Us Sheriff

**Attack**: Basic

The Vigilante can kill. However, if they kill someone they shouldn't, they instead kill themselves. Framed players are guaranteed to die without the risk of the Vigilante misfiring.

**Game Options**

| Name | Description | Type | Default |
|------|-------------|------|---------|
| Misfire Kills The Target | Whether the target is killed if the Vigilante misfires | Toggle | False |
| Vigilante Can Kill Again If Target Was Innocent | Whether the Vigilante can continue shooting even after getting a shot wrong | Toggle | False |
| Vigilante Cannot Shoot Round One | Self descriptive | Toggle | True |
| How Is The Vigilante Notified Of Their Target's Innocence | Whether the Vigilante is notified of their target's innocent upon misfire | String | Never |
| How Does Vigilante Die | Dictates how does the Vigilante die, should they kill or attempt to kill someone they shouldn't | String | Immediately |