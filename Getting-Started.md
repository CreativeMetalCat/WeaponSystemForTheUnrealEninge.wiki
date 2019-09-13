# Getting Started<br/><br/>
## How To Use Weapons<br/><br/>
Weapon has set of functions that can be called by the owner or any object that can access weapon's functions<br/>
_Example:_<br/>
![Example1](https://github.com/CreativeMetalCat/WeaponSystemForTheUnrealEninge/blob/master/wikiexp1.png)<br/>
In this example object calls function fire of Weapon, where only thing that is needed is location of the shot(_where bullet should came out of_) and rotation of that location<br/><br/>

This is how every function of the weapon works<br/>

## NEW
## Creation and handling of the weapon<br/>
![Default values](https://github.com/CreativeMetalCat/WeaponSystemForTheUnrealEninge/blob/master/wikiexp2.1.png)
* **Time since last shot** <br/>
Editing this value will not change anything because it's checked on the tick and set automaticly.Used by other objects
* **is Shooting** <br/>
Editing this value will not change anything because it's checked on the tick and set automaticly.Used by other objects
* **Primary Ammo In The Clip**<br/>
Amounf of ammo that weapon currently has in the clip. Primarly used if weapon is supposed to be picked up<br/>

* **Primary Amount Of Ammo**<br/>
Amount of ammo that weapon currently has in total<br/>
* **Data**<br/>
This value is beening changed according to the weapon's name<br/>

* **Can Be Picked Up**<br/>
If Weapon is not supposed to be located in the world and be picked up flag must be checked of 
.<br/>
**If object is supposed to have this weapon(_like player_) FLAG MUST BE CHEKED-OUT**
* **Weapon Data**<br/>
Most important part of all of the values<br/>
Is used during constraction to read from DataTable base values of the weapon<br/>

* **Secondary Ammo In The Clip**<br/>
Amounf of ammo that weapon currently has in the clip. Primarly used if weapon is supposed to be picked up<br/>

* **Secondary Amount Of Ammo**<br/>
Amount of ammo that weapon currently has in total<br/>

## OLD
## Creation and handling of the weapon<br/>
![Default values](https://github.com/CreativeMetalCat/WeaponSystemForTheUnrealEninge/blob/master/wikiexp2.png)

* **Time since last shot** <br/>
Editing this value will not change anything because it's checked on the tick and set automaticly.Used by other objects
* **is Shooting** <br/>
Editing this value will not change anything because it's checked on the tick and set automaticly.Used by other objects
* **Primary Ammo In The Clip**<br/>
Amounf of ammo that weapon currently has in the clip. Primarly used if weapon is supposed to be picked up<br/>

* **Primary Amount Of Ammo**<br/>
Amount of ammo that weapon currently has in total<br/>
* **Data**<br/>
This value is beening chaneg according to the weapon's name<br/>

* **Can Be Picked Up**<br/>
If Weapon is not supposed to be located in the world and be picked up flag must be checked of 
.<br/>
**If object is supposed to have this weapon(_like player_) FLAG MUST BE CHEKED-OUT**
* **Weapon Name**<br/>
Most important part of all of the values<br/>
Is used during constraction to read from DataTable base values of the weapon<br/>

* **Secondary Ammo In The Clip**<br/>
Amounf of ammo that weapon currently has in the clip. Primarly used if weapon is supposed to be picked up<br/>

* **Secondary Amount Of Ammo**<br/>
Amount of ammo that weapon currently has in total<br/>