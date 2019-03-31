# How to create new weapon
1. Open table - Weapons 
2. Add new Row name it as you want
3. Fill data as you want

Rifle example:
![Rifle](https://github.com/CreativeMetalCat/WeaponSystemForTheUnrealEninge/blob/master/wikiexp4.png)
## Notes
1. If you want easy way of using reading weapon data 
* Create new entry in the WeaponType enum
* When you need data just convert enum to string than to name and you will be able to access weapon data without need to worry about it's name

![Enum](https://github.com/CreativeMetalCat/WeaponSystemForTheUnrealEninge/blob/master/wikiexp5.png)

2. Some of the values are not being used in the example project
3. If you want to add or delete values of the weapon you need to modify WeaponData struct
4. Value Type in the data table is meant for use for the animations, to be able to make few weapons use same animtions without modifing anim blueprint or else
![Useless image](https://github.com/CreativeMetalCat/WeaponSystemForTheUnrealEninge/blob/master/wikiexp6.png)