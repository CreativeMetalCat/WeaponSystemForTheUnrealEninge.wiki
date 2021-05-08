# Weapon System
## Enum To String in BPA_WeaponBase
1. Open the BPA_WeaponBase blueprint
2. Delete those nodes
![get data row and set data, but ones that aren't connected](https://github.com/CreativeMetalCat/WikiPictures/blob/master/fix1.png)
3. Compile
4. Done!
### Supposed result ![bade nodes are gone!](https://github.com/CreativeMetalCat/WikiPictures/blob/master/fix2.png)

## Decals get stretched
Due to the different projects needed to calculate decals differently current system uses info from hit event
To fix this you may want to make decal rotation calculations to use `ImpactNormal`
To do that
1. Open `C:/Users/MetalCat/Documents/Unreal Projects/WeaponSystem/Content/WeaponSystem/WeapponFireComponents/BPA_WeaponFireComponentBase.uasset`
2. Find function `ProcessHit`
3. Find `FindLookAtRotation`
4. Replace input for `Target` with `ImpactNormal` from `HitData`(input of the function)
In the end it would look like that:
![Result](https://github.com/CreativeMetalCat/WeaponSystemForTheUnrealEninge/blob/master/wikiexp8.png)
***
# Example Classes
## Bullets don't fly in the middle of the screen
Currently in the example code of `BPA_FirstPersonCharacter` it uses gun's end to calculate location and rotation of the bullet/trace
To fix this you can use camera's transform for calculations
 ![Relpace FP_Gun with Camera](https://github.com/CreativeMetalCat/WeaponSystemForTheUnrealEninge/blob/master/wikiexp7.png)
