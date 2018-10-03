# Weapons
      Weapons in this Code are all sub-classes of a base class 'Weapon'
## Weapon Types:
   ### Shoot
      Shoot weapons are weapons that fire a long distance shot of some sort, i.e hitscan or projectile.
   ### Melee
      Melee weapons are usually close quarters and involve swinging and hitting things with a held object i.e sword

# Weapon
### Use of this class
This class is used as a base class for all Weapon Controllers (scripts that control how a weapon works and does damage).
It contains variables that are relevant in all weapons, i.e. ```damage```, and some base functions that can be overridden or can be called for every weapon subclass i.e ```EnableWeapon()``` or ```OnWeaponEnable()```



## Variables
 | Name | Type | Description |
 | --- | --- | --- |
 | weaponType | enum WeaponType | The type of weapon that this object is (Shoot, Melee) | 
 | isPickup | bool | Whether or not the current instance of the 'Weapon' is in the player's hands (```false```) or existing in the world (```true```) |
 | 

