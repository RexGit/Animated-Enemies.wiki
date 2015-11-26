Animated Enemies offers a variety of note tags to allow you to further customize individual enemies.  

All note tags go in the Enemy's note section.

# General Enemies

#### Enemy Scale : _amount_
Multiplies the size of the enemy by the amount.  
For example, Enemy Scale: 1.5 will make the enemy 1.5x larger than normal.

# [[SV Battlers|About-SV-Battlers]]

####[SV Animated] ##LEGACY
Sets the enemy to use an SV Battler, if one exists for it. If not, it'll throw an error.

#### SV Sprite: _sprite_
Sets the enemy to use the specified SV Battler. You don't need a matching battler in either enemy folders with this tag.

####[Collapse]
This Enemy will use collapse animations regardless of parameter settings.

####[No Collapse]
This Enemy will not use collapse animations regardless of parameter settings.

####SV Motion: _motion_
The enemy will use this [[motion|motions]] when attacking.

####SV Weapon: _id_
The enemy will attack with the weapon using the weapon with the id(found in the database) specified.
So for example, starting a new project and using SV Weapon: 3 would have the enemy use a cane.

####SV Weapon Scale: _amount_
multiplies the size of the weapon by this amount.
	 
####SV Weapon Anchor: x,y
sets the weapon's anchor point to this. This is useful if the weapon doesn't line up with the sprite.
By default, it's set to .5,1
  
####SV Anchor: x,y
Sets the battler's anchor point to this. This is useful if the SV Battler appears to be floating.
  

# [[Static Battlers|About-Static-Battlers]]

####[Breathless]
This enemy doesn't use breathing animations.

####[Float]
This enemy has a floating effect similar to rm2k3's.

####Breath Control: _speedScale,xScale,yScale_
This modifies the Enemy's breathing animation.  
The default values are: Breath Control: 50,5,25  
_speedScale_ is the speed of the animation. Higher values mean faster breathing.  
_xScale_ is how far the enemy is allow to squash and stretch width-wise.  
_yScale_ is how far the enemy is allow to squash and stretch height-wise.  