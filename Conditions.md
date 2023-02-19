# Conditions



## Condition list

Holds a set of [condition items](#condition-items) and provides an interface to add, remove, copy, paste, edit and reorder them. The list itself and individual condition items are controlled via context menus, accessible by clicking on the right arrow button in the tree header above the list and next to the condition item. Up/down arrows inside the list are used to reorder items. The condition parameter editor is accessible by clicking anywhere 
inside the `Edit` table cell. Condition items can be grouped. See below for available [Logical operators](#logical-operators).

### Evaluation

Conditions in the list are evaluated top-to-bottom. Unlike the [Creation Kit](https://www.creationkit.com/index.php?title=Category:Conditions), IED has no evaluation order of precedence that is dependent on logical operators - grouping must be used to form complex expressions. 

#### Logical operators

* `AND` - Next item on the list is not evaluated if the result is `false`.
* `OR` - Next item on the list is not evaluated if the result is `true`. This is the default operator.
* `NOT` - Reverses the result (`true` => `false`, `false` => `true`). 


***

For example, conditions on the list in the image below are evaluated as `((A AND B) OR (C AND D))`.

![](https://i.imgur.com/CPy1DLf.png)

## Primary condition items

### Type
Returns `true` if an item of a particular type is either equipped or displayed in the selected `Slot` (left/right hand disambiguation), depending on `Match` parameters, and all defined additional parameters are satisfied.

#### Primary parameter
* `Slot`

#### Additional parameters
* [!] `Form`: Slot must contain the specified form.
* [!] `Keyword`: Atleast one form must have the specified keyword.

#### Options
* `Match`: `Equipped` (`Or`) `Displayed` (Any/This) - information about these parameters is available via the in-game tooltip.

***

### Form
Returns `true` if the specified `Form` is either equipped, displayed or present in the inventory, depending on `Match` parameters, and all defined additional parameters are satisfied. 

Unticking both `Equipped` and `Displayed` match parameters enables inventory presence testing.

#### Primary parameter
* `Form`

#### Additional parameters
* [!] `Keyword`: Form must have the specified keyword.
* `Count` (presence mode only): If ticked, inventory item count must match according to the selected comparison operator and value. If unticked, the item must be present in the inventory (count must be greater than 0).

#### Options
* `Match`: `Equipped` (`Or`) `Displayed` (Any/This) - information about these parameters is available via the in-game tooltip.

***

### Keyword
Returns `true` if a form with the specified `Keyword` is either equipped, displayed or present in the inventory, depending on `Match` parameters, and all defined additional parameters are satisfied. 

Unticking both `Equipped` and `Displayed` match parameters enables inventory presence testing.

#### Primary parameter
* `Keyword`

#### Options
* `Match`: `Equipped` (`Or`) `Displayed` (Any/This) - information about these parameters is available via the in-game tooltip.

***

### Biped
Returns `true` if the specified `Biped` slot is occupied and all defined additional parameters are satisfied. 

#### Primary parameter
* `Biped`

#### Additional parameters
* [!] `Form`: Biped slot must contain the specified form.
* [!] `Keyword`: Form in the biped slot must have the specified keyword.
* [!] `Is bolt`: Form in the biped slot must be a bolt (ammo).
* [!] `Is visible`: Item in the biped slot must have visible geometry.

#### Options
* `Match skin`: Form in the biped slot must match the current skin armor form. Negator on the `Form` parameter applies. Useful if you need to detect whether the actor has bare feet/hands/body.

***

### Actor
Returns `true` if all defined additional parameters are satisfied or if no additional parameters are defined.

#### Additional parameters
* [!] `Form`: Must be the specified actor.
* [!] `Keyword`: Actor must have the specified keyword.

***

### NPC
Returns `true` if all defined additional parameters are satisfied or if no additional parameters are defined. 

#### Additional parameters
* [!] `Form`: Actor must have the specified ActorBase.
* [!] `Keyword`: Actor's ActorBase must have the specified keyword.

#### Options
* `Match template if temporary`: Match `Form` against the first non-temporary template in the chain if ActorBase is a temporary form.

***

### Race
Returns `true` if all additional parameters are satisfied or if no additional parameters are defined.

#### Additional parameters
* [!] `Form`: Actor must have the specifiedrace.
* [!] `Keyword`: Actor's race must have the specified keyword.
* [!] `Is playable`: Actor's race must be playable.
* [!] `Is child`: Actor's race must be a child race.

***

### Furniture
Returns `true` if the actor is currently occupying furniture and all additional parameters are satisfied.

#### Additional parameters
* [!] `Form`: Actor must be occupying the specified furniture.
* [!] `Keyword`: Occupied furniture must have the specified keyword.
* [!] `Is laying down`: Actor must be occupying a bed or laydown marker.

***

### Location
Returns `true` if the actor is currently in a location and both or either defined additional parameter is satisfied, depending on the the `Match either` parameter.

#### Additional parameters
* [!] `Form`: Actor must be in the specified location.
* [!] `Keyword`: Actor's location must have the specified keyword.

#### Options
* `Match parent`: `Form` and `Keyword` parameters are matched against the current location as well as any of it's parents. This is enabled by default.
* `Match either`: If both `Form` and `Keyword` are set, evaluates to true if either match. If this is unchecked, both must match.

***

### Worldspace
Returns `true` if the actor is currently in a worldspace and all defined additional parameters are satisfied.

#### Additional parameters
* [!] `Form`: Actor must be in the specified worldspace.

#### Options
* `Match parent`: If the actor is in a small worldspace, match `Form` against its parent worldspace as well.

***

### Package
Returns `true` if the actor is currently running a package and all additional parameters are satisfied.

#### Additional parameters
* [!] `Form`: Actor must be running the specified package.
* [!] `Type`: Actor must be running a package of the specified type.

***

### Weather
Returns `true` if a weather is active and all defined additional parameters are satisfied.

#### Additional parameters
* [!] `Form`: Current weather must match the specified form.
* [!] `Class`: Current weather must be the specified class.

***

### Global
Returns `true` if the global variable specified by `Form` matches according to the selected comparison operator and value.

#### Primary parameter
`Form`: The global variable form to match against.

***

### Riding
Returns `true` if the actor is riding a mount and all defined additional parameters are satisfied.

#### Additional parameters
* [!] `Form`: Mounted actor must have the specified ActorBase.
* [!] `Keyword`: Mounted actor must have the specified keyword.
* [!] `Race`: Mounted actor must have the specified race.
* `Is horse`: Mounted actor must be a horse.

***

### Ridden
Returns `true` if the actor is a ridden mount all additional parameters are satisfied.

#### Additional parameters
* [!] `Form`: Mounting actor must have the specified ActorBase.
* [!] `Keyword`: Mounting actor must have the specified keyword.
* [!] `Race`: Mounting actor must have the specified race.

***

### Presence
Runs various matches on the current item, primarily intended for use in filters. Returns `true` if all defined additional parameters are satisfied. 

The 'current' item is one that is being considered or was already selected depending on where the condition is used. For example, in a filter it would be the former and in an equipment override the latter.

WARNING: Don't use the `Displayed` parameter on conditions added to equipment display slots, you'll get unpredictable results. 

#### Additional parameters
* `Equipped`: Item must be equipped. If a biped slot is specified, the item must be present in it.
* `Displayed`: Item must be displayed. If an equipment display slot is specified, the item must be present in it. 
* `Is available`: Used to mimic equipment slot selection behavior in last-equipped mode. Calculates availability by subtracting from inventory count for each equipped/displayed instance of the item, if the difference is greater than 0 the result is true. Note that each instance of the item consumed by a variable in last-equipped mode is subtracted as well.
* `Is bolt`: Item must be ammo and have the bolt flag set.
* `Is playable`: Item must be playable.
* `Must be favorited`: Item must be favorited.
* [!] `Equip slot`: Item must use the specified equip slot.

***

### Idle
Returns `true` if an idle is playing on the actor and all additional parameters are satisfied.

#### Additional parameters
* [!] `Form`: The idle must be the specified form.

***

### Skeleton signature
Returns `true` if the selected parameter is satisfied.

#### Primary parameters
* `ID`: Skeleton must have the specified ID. The ID is defined as NiIntegerExtraData in the mesh.
* `Signature`: Skeleton must have the specified signature. The signature is a fnv1a hash generated internally by IED from various data found on the skeleton. You can find it for any loaded skeleton mesh by using the skeleton explorer tool built into the plugin (Tools->Diagnostics menu).

***

### Skeleton signature
Returns `true` if the selected parameter is satisfied.

#### Primary parameters
* `ID`: Skeleton must have the specified ID. The ID is defined as NiIntegerExtraData in the mesh.
* `Signature`: Skeleton must have the specified signature. The signature is a fnv1a hash generated internally by IED from various data found on the skeleton. You can find it using the skeleton explorer tool built into the plugin (Tools->Diagnostics menu).

***

### Faction
Returns `true` if the actor is in the specified faction and all defined additional parameters are satisfied. 

#### Additional parameters
* [!] `Rank`: Actor's rank in the specified faction must match according to the selected comparison operator and value.

***

### Effect
Returns `true` if all defined additional parameters are satisfied. 

#### Additional parameters
* [!] `Form`: Actor must have the specified active effect.
* [!] `Keyword`: Actor must atleast one active effect with the specified keyword.

***

### Variable
Returns `true` if the chosen IED variable from a specified source matches according to the selected comparison operator and value. Always returns `false` if the variable doesn't exist.

#### Primary parameters
* `Source`: The actor(s) from which the variable will be sourced:
  * `Any`: Any actor.
  * `Self`: Actor on which the condition is running.
  * `Actor`: Actor specified by the `Form` parameter.
  * `NPC`: Any actor that has ActorBase specified by the `Form` parameter.
  * `Race`: Any actor that has race specified by the `Form` parameter.
  * `Player horse`: Last ridden player horse.
  * `Mounted actor`: Actor which is mounted by the actor on which the condition is running.
  * `Mounting actor`: Actor which is mounting the actor on which the condition is running.

#### Additional parameters
* `Form`: Specifies the form used with `Actor`, `NPC` and `Race` sources.

***

### Perk
Returns `true` if the actor has the specified perk and all defined additional parameters are satisfied. 

#### Additional parameters
* [!] `Rank`: Actor's perk rank must match according to the selected comparison operator and value.

***

### Cell
Returns `true` if the actor is in a cell and all defined additional parameters are satisfied. 

#### Additional parameters
* [!] `Form`: Cell must match the specified form.
* [!] `Is interior`: Cell must be an interior cell.
* [!] `Public cell`: Cell must flagged as a public area.

