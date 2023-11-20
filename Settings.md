
# Common Settings

## Layer

| Name | Description | Type | Default |
|------|-------------|------|---------|
| Layer | The percentage probability of the specified type appearing in game | Percentage | 0% |
| Layer Count | How many instances of the specified type should spawn in Custom Mode, for certain layers it's the number of pairs | Number | 1 |
| Layer Is Unique | Dictates whether only one of the specified type should spawn in All Any/Role Lists | Toggle | Off |
| Ability Cooldown | The cooldown on the ability's button, if any | Time | 25s |
| Ability Duration | How long does the ability last for | Time | 10s |
| Ability Delay | How much time must pass for the ability to trigger | Time | 5s |
| Max Ability Uses | How many times can the ability be used if there's a limit on it | Number | 5 |

***Keep in mind not all layers have to have these types of settings, these settings mentioned above are the most common type of settings for all layers.***

## Alignments

| Name | Description | Type | Default |
|------|-------------|------|---------|
| Max Count | Dictates the maximum number of roles from the alignment will spawn | Number | 5 |

## Factions

| Name | Description | Type | Default |
|------|-------------|------|---------|
| Max/Min Role Count | Dictates the minimum/maximum number of roles from the faction will spawn (not a hard cap since role gen might go out of bounds) | Number | 5 |
| Faction Can Vent | Dictates whether members of this faction can vent, this is then overriden by the specific venting settings for the roles | Toggle | True if not Crew |
| Vision | How far can members of the faction see | Factor | 1x for Crew, 2x for Intruders and Syndicate, 1.5x for Neutrals |
| Flashlights | Dictates whether members of the faction use a flashlight or not | Toggle | False |

## Non-Role Layers

| Name | Description | Type | Default |
|------|-------------|------|---------|
| Max/Min Layer Type | Dictates the minimum/maximum number of layers of the mentioned type will spawn | Number | 5 |

-----------------------