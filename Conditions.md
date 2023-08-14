
# Condition list

Holds a set of [condition items](#primary-condition-items) and provides an interface to add, remove, copy, paste, edit and reorder them. The list itself and individual condition items are controlled via context menus, accessible by clicking on the right arrow button in the tree header above the list and next to the condition item. Up/down arrows inside the list are used to reorder items. The condition parameter editor is accessible by clicking anywhere 
inside the `Edit` table cell. Condition items can be grouped. See below for available [Logical operators](#logical-operators).

## Evaluation

Conditions on the list are evaluated top-to-bottom. Unlike the [Creation Kit](https://www.creationkit.com/index.php?title=Category:Conditions), IED has no evaluation order of precedence that is dependent on logical operators - grouping must be used to form complex expressions. 

### Logical operators

* `AND` - Next item is not evaluated if the result is `false`.
* `OR` - Next item is not evaluated if the result is `true`. This is the default operator.
* `NOT` - Reverses the result (`true` => `false`, `false` => `true`). 

***

For example, conditions on the list in the image below are evaluated as `((A AND B) OR (C AND D))`.

![](https://user-images.githubusercontent.com/66538381/219951110-0134ea7d-56b0-4349-be84-4edbd5cf00e2.png)

# Primary condition items

## Type
Returns `true` if an item of a particular type is either equipped or displayed in the selected `Slot`, depending on `Match` parameters, and all defined additional parameters are satisfied. `Slot` can be set to match left/right hand items individually.

### Primary parameter
* `Slot`

### Additional parameters
* [!] `Form`: Slot must contain the specified form.
* [!] `Keyword`: Atleast one form must have the specified keyword.
* [!] `Is bolt`: `Slot` must be set to `Ammo` and a bolt quiver must be either equipped or displayed, depending on `Match` options.

### Options
* `Match`: `Equipped` (`Or`) `Displayed` (Any/This) - information about these parameters is available via the in-game tooltip.

***

## Form
Returns `true` if the specified `Form` is either equipped, displayed or present in the inventory, depending on `Match` parameters, and all defined additional parameters are satisfied. 

Unticking both `Equipped` and `Displayed` match parameters enables inventory presence testing.

### Primary parameter
* `Form`

### Additional parameters
* [!] `Keyword`: Form must have the specified keyword.
* `Count` (_**not available in Gear nodes view**_): If ticked, inventory item count must match according to the selected comparison operator and value. If unticked, the item must be present in the inventory (count must be greater than 0). **Only available in presence mode.**

### Options
* `Match`: `Equipped` (`Or`) `Displayed` (Any/This) - information about these parameters is available via the in-game tooltip.

***

## Keyword
Returns `true` if a form with the specified `Keyword` is either equipped, displayed or present in the inventory, depending on `Match` parameters. 

Unticking both `Equipped` and `Displayed` match parameters enables inventory presence testing.

### Primary parameter
* `Keyword`

### Options
* `Match`: `Equipped` (`Or`) `Displayed` (Any/This) - information about these parameters is available via the in-game tooltip.

***

## Hand
Returns `true` if an item is detected in the right or left (if `Left` is ticked) hand and all defined additional parameters are satisfied.

### Additional parameters
* `Form`
* `Keyword`
* `Equip slot`: The form must have this equip slot configured.
* `Type`: The form must be of this type.

### Options
* `Left`: Check the left hand slot.

***

## Biped
Returns `true` if the specified `Biped` slot is occupied and all defined additional parameters are satisfied. 

### Primary parameter
* `Biped`

### Additional parameters
* [!] `Form`: Biped slot must contain the specified form.
* [!] `Keyword`: Form in the biped slot must have the specified keyword.
* [!] `Is bolt`: Form in the biped slot must be a bolt (ammo).
* [!] `Is visible`: Item in the biped slot must have visible geometry.

### Options
* `Match skin`: Form in the biped slot must match the current skin armor form. Negator on the `Form` parameter applies. Useful if you need to detect whether the actor has bare feet/hands/body.

***

## Actor
Returns `true` if all defined additional parameters are satisfied or if no additional parameters are defined.

### Additional parameters
* [!] `Form`: Must be the specified actor.
* [!] `Keyword`: Actor must have the specified keyword.

***

## NPC
Returns `true` if all defined additional parameters are satisfied or if no additional parameters are defined. 

### Additional parameters
* [!] `Form`: Actor must have the specified base form.
* [!] `Keyword`: Actor's base form must have the specified keyword.

### Options
* `Match template if temporary`: Match `Form` against the first non-temporary template in the chain if the base form is a temporary form.

***

## Race
Returns `true` if all additional parameters are satisfied or if no additional parameters are defined.

### Additional parameters
* [!] `Form`: Actor must have the specified race.
* [!] `Keyword`: Actor's race must have the specified keyword.
* [!] `Is playable`: Actor's race must be playable.
* [!] `Is child`: Actor's race must be a child race.

***

## Furniture
Returns `true` if the actor is currently occupying furniture and all defined additional parameters are satisfied.

### Additional parameters
* [!] `Form`: Actor must be occupying the specified furniture.
* [!] `Keyword`: Occupied furniture must have the specified keyword.
* [!] `Is laying down`: Actor must be occupying a bed or laydown marker.

***

## Location
Returns `true` if the actor is currently in a location and both or either defined additional parameter is satisfied, depending on the the `Match either` parameter.

### Additional parameters
* [!] `Form`: Actor must be in the specified location.
* [!] `Keyword`: Actor's location must have the specified keyword.

### Options
* `Match parent`: `Form` and `Keyword` parameters are matched against the current location as well as any of it's parents. This is enabled by default.
* `Match either`: If both `Form` and `Keyword` are set, evaluates to true if either match. If this is unchecked, both must match.

***

## Worldspace
Returns `true` if the actor is currently in a worldspace and all defined additional parameters are satisfied.

### Additional parameters
* [!] `Form`: Actor must be in the specified worldspace.

### Options
* `Match parent`: If the actor is in a small worldspace, match `Form` against its parent worldspace as well.

***

## Package
Returns `true` if the actor is currently running a package and all defined additional parameters are satisfied.

### Additional parameters
* [!] `Form`: Actor must be running the specified package.
* [!] `Type`: Actor must be running a package of the specified type.

***

## Weather
Returns `true` if a weather is active and all defined additional parameters are satisfied.

### Additional parameters
* [!] `Form`: Current weather must match the specified form.
* [!] `Class`: Current weather must be the specified class.

***

## Global
Returns `true` if the global variable specified by `Form` matches according to the selected comparison operator and value.

### Primary parameter
`Form`: The global variable form to match against.

***

## Riding
Returns `true` if the actor is riding a mount and all defined additional parameters are satisfied.

### Additional parameters
* [!] `Form`: Mounted actor must have the specified base form.
* [!] `Keyword`: Mounted actor must have the specified keyword.
* [!] `Race`: Mounted actor must have the specified race.
* `Is horse`: Mounted actor must be a horse.

***

## Ridden
Returns `true` if the actor is a mount ridden by another actor and all additional parameters are satisfied.

### Additional parameters
* [!] `Form`: Mounting actor must have the specified base form.
* [!] `Keyword`: Mounting actor must have the specified keyword.
* [!] `Race`: Mounting actor must have the specified race.

***

## Presence
Runs various matches on the current item, primarily intended for use in filters. Returns `true` if all defined additional parameters are satisfied. 

The 'current' item is one that is being considered or was already selected depending on where the condition is used. For example, in a filter it would be the former and in an equipment override the latter.

WARNING: Don't use the `Displayed` parameter on conditions added to equipment display slots, you'll get unpredictable results. 

### Additional parameters
* `Equipped`: Item must be equipped. If a biped slot is specified, the item must be present in it.
* `Displayed`: Item must be displayed. If an equipment display slot is specified, the item must be present in it. 
* `Is available`: Used to mimic equipment slot selection behavior in last-equipped mode. Calculates availability by subtracting from inventory count for each equipped/displayed instance of the item, if the difference is greater than 0 the result is true. Note that each instance of the item consumed by a variable in last-equipped mode is subtracted as well.
* `Is bolt`: Item must be ammo and have the bolt flag set.
* `Is playable`: Item must be playable.
* `Must be favorited`: Item must be favorited.
* [!] `Equip slot`: Item must use the specified equip slot.

***

## Idle
Returns `true` if an idle is playing on the actor and all defined additional parameters are satisfied.

### Additional parameters
* [!] `Form`: The idle must be the specified form.

***

## Skeleton
Returns `true` if the selected parameter is satisfied.

### Primary parameters
* `ID`: Skeleton must have the specified ID. The ID is defined as NiIntegerExtraData in the mesh.
* `Signature`: Skeleton must have the specified signature. The signature is a fnv1a hash generated internally by IED from various data found on the skeleton. You can find it using the skeleton explorer tool built into the plugin (Tools->Diagnostics menu).

***

## Faction
Returns `true` if the actor is in the specified faction and all defined additional parameters are satisfied. 

### Primary parameter
* `Form`: The faction form.

### Additional parameters
* [!] `Rank`: Actor's rank in the specified faction must match according to the selected comparison operator and value.

***

## Effect
Returns `true` if and active effect is running on the actor and all defined additional parameters are satisfied. 

### Additional parameters
* [!] `Form`: Actor must have the specified active effect.
* [!] `Keyword`: Actor must atleast one active effect with the specified keyword.

***

## Variable
Returns `true` if the chosen IED variable from a specified source matches according to the selected comparison operator and value. Always returns `false` if the variable doesn't exist.

**_Unavailable on variable conditions_**

### Primary parameters
* `Source`: The actor(s) from which the variable will be sourced:
  * `Any`: Any actor.
  * `Self`: Actor on which the condition is running.
  * `Actor`: Actor specified by the `Form` parameter.
  * `NPC`: Any actor that has the base form specified by the `Form` parameter.
  * `Race`: Any actor that has race specified by the `Form` parameter.
  * `Player horse`: Last ridden player horse.
  * `Mounted actor`: Actor which is mounted by the actor on which the condition is running.
  * `Mounting actor`: Actor which is mounting the actor on which the condition is running.

### Additional parameters
* `Form`: Specifies the form used with `Actor`, `NPC` and `Race` sources.

***

## Perk
Returns `true` if the actor has the specified perk and all defined additional parameters are satisfied. 

### Primary parameter
* `Form`: The perk form.

### Additional parameters
* [!] `Rank`: Actor's perk rank must match according to the selected comparison operator and value.

***

## Cell
Returns `true` if the actor is in a cell and all defined additional parameters are satisfied. 

### Additional parameters
* [!] `Form`: Cell must match the specified form.
* [!] `LTI flags`: Cell must have atleast one of the specified lighting template inheritance flags set. This parameter is ignored if no flags are set.
* [!] `Is interior`: Cell must be an interior cell.
* [!] `Public cell`: Cell must be flagged as a public area.
* [!] `Uses sky lighting`: Cell must have `Show sky` and `Uses sky lighting` flags set.

***

## Node
Returns `true` if the CME node specified by the `Node` parameter has a visible geometry node anywhere below its hierarchy. Returns `false` if the CME node doesn't exist.

**_Only available under positioning offsets and physics overrides_**

This condition drives IED's dynamic offset functionality. Gear nodes may have conditional offsets configured to reposition based on **geometry detetected on other gear nodes**, not based on what's equipped. 

### Primary parameter
* `Node`: The CME node to look under.

### Additional parameters
* `Biped`: Unless this set to 'None', it searches the `Node` hierarchy for the geometry node found in the specified biped slot. If a geometry node cannot be retrieved from the biped slot for any reason, the condition returns `false`.

### Options
* `Ignore scabbards`: Don't count scabbard nodes as visible geometry. Scabbard nodes are detected by name ('Scb' and 'ScbLeft').

***

## Group
A special condition item used to group expressions.

See [Evaluation](#Evaluation).

# Extra condition items

## Actor value
Returns `true` if the actor value specified by the `Value` parameter matches according to the selected comparison operator and value.

### Primary parameter
* `Value`: The actor value to match against.

***

## Angry with player
Returns `true` if the actor is not player and has the `Angry with player` flag set.

***

## Bleeding out
Returns `true` if the actor has the `In bleedout animation flag` flag set.

***

## Bribed by player
Returns `true` if the actor is not player and has the `Bribed by player` flag set.

***

## Can dual wield
Returns `true` if the actor can dual wield one-handed weapons, according to race and combat style data. Always true for player.

***

## NPC class
Returns `true` if the actor has a class set and all defined additional parameters are satisfied. 

### Additional parameters
* [!] `Form`: Class must match the specified form.

***

## Combat style
Returns `true` if the actor has a combat style set and all defined additional parameters are satisfied. 

### Additional parameters
* [!] `Form`: Combat style must match the specified form.

***

## Day of the week
Returns `true` if day of the week matches the value specified by `Day`.

### Primary parameter
* `Day`: Day of the week value to match.

***

## Essential
Returns `true` if the actor's base form is flagged as essential.

***

## Humanoid skeleton
Returns `true` if the actor has a humanoid skeleton, determined by the skeleton signature.

Vanilla/XPMSSE default, beast and child skeletons are considered humanoid.

***

## In combat
Returns `true` if the actor is in combat.

***

## In dark area
Returns `true` if the actor is in a worldspace or interior cell with low ambient lighting.

Ambient light level is read from sky data in exteriors and interior cells with sky lighting enabled.

In interior cells _without_ sky lighting, the light level is read from either (in order of priority):

1. The room's lighting template if actor is the player and currently within the bounds of a room marker
2. The cell's lighting template if the ambient color inheritance flag is set
3. Interior cell data

Note: the `fTorchLightLevelNight` game setting that defines the ambient light level threshold below which NPCs in exteriors equip torches at night also affects this condition. Interior ambient light level threshold can be changed by adjusting `Miscellaneous:InteriorAmbientLightThreshold` in the plugin INI.

***

## In dialogue
Returns `true` if the actor is the player and is in dialogue with an NPC or if the actor is an NPC and is in dialogue with the player.

Never returns true if the actor is an NPC and is conversing with another NPC.

***

## In first person
Returns `true` if the actor is the player and is currently in first person mode.

***

## In interior cell
Returns `true` if the actor is in an interior cell.

***

## In killmove
Returns `true` if the actor is in a killmove.

***

## In merchant faction
Returns `true` if the actor is in a merchant faction with rank greater than -1.

***

## In owned cell
Returns `true` if the actor is currently in an owned cell.

This condition only tests for presence of an owner form, it doesn't matter which form that is.

***

## In player enemy faction
Returns `true` if the actor is in a faction with rank greater than -1 that has the `Player is enemy` flag set.

***

## Interior ambient light level
Returns `true` if the interior ambient light level matches according to the selected comparison operator and value.

Note that if the actor is in an exterior cell, an interior cell with sky lighting or if ambient color data cannot be retrieved, the light level reading returns a negative value. Otherwise, the returned value is positive.

***

## In public cell
Returns `true` if the actor is currently in a cell flagged as public.

***

## In water
Returns `true` if the actor is in water.

***

## Is arrested
Returns `true` if the actor is currently under arrest.

***

## Is cell owner
Returns `true` if the actor is the cell owner or a member of the faction that owns the cell with rank > -1.

***

## Is child
Returns `true` if the actor is flagged as a child.

***

## Is commanded
Returns `true` if the actor is a commanded actor.

***

## Is sun above horizon
Returns `true` if the sun is at or above the horizon (at -90 - +90 degree angle during day hours).

***

## Is dead
Returns `true` if the actor is dead.

***

## Is female
Returns `true` if the actor's sex is female.

***

## Is flying
Returns `true` if the actor is currently flying.

***

## Is guard
Returns `true` if the actor is flagged as a guard.

***

## Is horse
Returns `true` if the actor has the `ActorTypeHorse` keyword.

***

## Is invulnerable
Returns `true` if the actor is flagged as invulnerable.

***

## Is laying down
Returns `true` if the actor is occupying a bed or laydown marker.

***

## Is mount
Returns `true` if the actor is a mount.

***

## Is riding mount
Returns `true` if the actor is riding a mount.

***

## Is NPC cell owner
Returns `true` if the actor's base form is the owner of the cell it is currently occupying.

***

## Is mount ridden
Returns `true` if the actor is a mount and currently being ridden.

***

## Is player
Returns `true` if the actor is the player.

***

## Is player's last ridden horse
Returns `true` if the actor is the horse which the player last rode.

***

## Is player teammate
Returns `true` if the actor is flagged as a player's teammate.

***

## Is sneaking
Returns `true` if the actor is sneaking.

***

## Is summonable.
Returns `true` if the actor is a summonable actor.

***

## Is unconscious
Returns `true` if the actor's current life state is unconscious.

***

## Is unique
Returns `true` if the actor is an unique actor.

***

## Keybind
Returns `true` if the current keybind state specified by the `ID` parameter matches according to the selected comparison operator and value.

### Primary parameters
* `State`: the keybind state to match.
* `ID`: the keybind string ID from which the state is read.

***

## Level
Returns `true` if the actor's level matches according to the selected comparison operator and value.

***

## Life state
Returns `true` if the actor's life state matches the specified `State`.

### Primary parameter
* `State`: the life state to match.

***

## Lighting template
Returns `true` if a lighting template is active and all defined additional parameters are satisfied. 

### Additional parameters
* [!] `Form`: Lighting template must match the specified form.

***

## Node monitor
Returns `true` if the result from the node monitor entry specified by `ID` is true (ie if the node is present).

### Primary parameter
* `ID`: The node monitor ID to check.

***

## Paralyzed
Returns `true` if the actor is currently paralyzed.

***

## Protected
Returns `true` if the actor is flagged as protected.

***

## Random percent
Has a `Percent` chance of returning `true`.

Note that the generated random decimal against which `Percent` is compared is semi-persistent. This is to avoid the condition flapping from `true` to `false` too often. The decimal will clear when the internal actor state is reset (ie when actor's 3D is reloaded, on a ninode update, etc..). Set ClearPlayerRandomPercentContainerOnSceneMove in the ini to clear it on the player each time you move into a different worldspace or interior cell.

### Primary parameter
* `Percent`: probability of the condition returning `true`.

***

## Shout/power equipped
Returns `true` if a shout or power is equipped and all defined parameters are satisfied.

### Additional parameters
* [!] `Form`: Equipped shout or power must be the specified form.

***

## SDS shield on back enabled
Returns `true` if the actor has shield-on-back enabled in Simple Dual Sheath.

***

## Sitting
Returns `true` if the actor is sitting.

***

## Is sleeping
Returns `true` if the actor is sleeping.

***

## Sun angle
Returns `true` if the sun angle matches according to the selected comparison operator and value.

+90 = lowest point (end night, begin day)  
0 = highest point (middle of the day/night)  
-90 = lowest point (end day, begin night)  

Sun angle readings are rounded to the nearest 5 degrees.

Note that this condition alone can not be used to distinguish day from night since the (invisible) sun travels across the sky during nighttime as well (seems to be the source of moonlight). If necessary, include the [Is sun above horizon](#is-sun-above-horizon) condition in your expression.

### Options
* `Absolute`: match against an absolute value of the current sun angle.

***

## Swimming
Returns `true` if the actor is currently swimming.

***

## Time of day
Returns `true` if any of the values selected under `Flags` match the current time of day (per climate data).

### Primary parameter
* `Flags`: Time of day values to match.

***

## Tresspassing
Returns `true` if the actor is currently tresspassing.

***

## Underwater
Returns `true` if the actor is underwater.

***

## Waiting for player
Returns `true` if the actor is a NPC and has `WaitingForPlayer` actor value set to 1.0.

***

## Weapon drawn
Returns `true` if the actor has its hands drawn.

Doesn't actually matter what it has equipped in hand.

***

## XP32 skeleton
Returns `true` if an XP32 skeleton is detected on the actor.

Signatures are used to identify the skeleton.
