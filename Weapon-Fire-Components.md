![f](https://github.com/CreativeMetalCat/WeaponSystemForTheUnrealEninge/blob/master/wikiexp3.png)
# What are they
Weapon fire components are objects used by Weapon to define what actions will happen on the call of the _Fire_ Function

## Creation 
### Important variables

* **Action Type**<br/>
Used to define what kind of an action it will do<br/>
[See Enum Action Type](https://github.com/CreativeMetalCat/WeaponSystemForTheUnrealEninge/wiki/Enums#default-values)

## Functions
* **Fire** - overridable<br/>
Function that is responsible for the action itself<br/>
Inputs are the same as in weapon(_rotation and location_), but with reference to weapon itself(_used to get basic weapon data, amount of ammo etc., is given automaticly_)<br/>
Is not only ment for shooting
