## Formulas

### Staleness
If move ignores staleness = 1
if not
```
S = [8, 7.594, 6.782, 6.028, 5.274, 4.462, 3.766, 2.954, 2.2]
staleness = 1 - ∑(Si/100)
```

### Rage
If percent < 35, rage = 1

If percent > 150, rage = 1.15

For percent between 35 and 150 use the formula
```
rage = 1 + ((percent - 35) * (1.15 - 1) / (150 - 35))
```

### Knockback
On training mode: staleness = 1, rage = 1
```
(((((((percent + damage * staleness) / 10 + (((percent + damage * staleness) * base_damage * (1 - (1 - staleness) * 0.3)) / 20)) * 1.4 * (200 / (weight + 100))) + 18) * (kbg / 100)) + bkb)) * (r * rage)
```

### Hitstun
*In-game param: battle_object, group 0, name 11, value: 0.4*

In-game, last frame is actionable
```
hitstun = knockback * 0.4
```
Real hitstun frames
```
hitstun = floor(knockback * 0.4) - 1
```

### Launch Speed
*In-game param: battle_object, group 0, name 21, value: 0.03*
```
launchSpeed = knockback * 0.03;
```

### Gravity knockback boost/decrease
Vertical knockback is affected by gravity if the target enters tumble, currently not using in-game formula since Brawl's formula isn't working with Smash 4 calculations and the real formula hasn't been discovered

*In-game param: fighter_param_common, name 280, value: 0.075*
*In-game param: fighter_param_common, name 281, value: 5*
```
Brawl's formula
verticalKnockback += (gravity - 0.075) * 5
```

Current calculator formula uses an approximation based on in-game results based on Marth vertical knockback is reduced by the gravity influence when Brawl's formula gives a boost of 0 and compared with most members of the cast even if these param values exist in Smash 4, real formula is being researched through param editing and testing

## Mechanics

### Tumble
*In-game param: battle_object, group 0, name 14, value: 32*

When hitstun > 32 frames the target will enter tumble animation, note that in game non-floored value is used so KB = 80 which gives 32 hitstun frames will not cause tumble

As a result when an attack deals more than 80 KB the target will enter tumble


### Jab lock
Jab lock mechanic: During non-teched tumble bouncing with a surface, the attacker has 25 frames to hit the target with a move that:

* Doesn't causes tumble
* Launches opponent on a non-positive vertical direction (pure horizontal knockback or spikes)

This can be used 3 times in a row, the target will be forced to standard get up and cannot use other get up options

Some examples of these cases:
* 361 angle moves that deal less than 60 KB (below 60 KB these attacks have a launch angle of 0 degrees)
* Spikes that deal less or equal than 80 KB
* Moves with angle 0 or 180 degrees

### Knockback, speed and distance
Knockback can be seen as a force vector that launches the target, the higher the knockback the speed the target is launched is faster and the distance travelled increases

In-game there can be seen two types of speeds that affect the target position per frame
* Character speed: affected by directional inputs, attacks, gravity and fall speed
* Launch speed: used when being launched

When hit, the target enters hitlag and makes character speed = 0, during hitstun you cannot change character speed using inputs but gravity will be used each frame when not grounded

Launch speed is calculated with the launch speed formula using the horizontal and vertical component of knockback
```
horizontalLaunchSpeed = knockback * cos(launchAngle) * 0.03
verticalLaunchSpeed = ((knockback * sin(launchAngle)) + additionalGravityKB) * 0.03
```

Launch speed decreases each frame using a decay value until speed equals 0 or the character enters an input out of hitstun

*In-game param: fighter_param_common, name 290, value: 0.051*
```
horizontalLaunchSpeed -=  0.051 * cos(launchAngle)
verticalLaunchSpeed -= 0.051 * sin(launchAngle)
```

Gravity and fall speed are added if character is in the air, it uses the following formula
```
verticalCharacterSpeed -= gravity;
verticalCharacterSpeed = Max(verticalCharacterSpeed, -fall_speed)
```

Each frame gravity decreases vertical Character speed however this speed cannot be lower than the character's fall speed

If character is in the ground
```
verticalCharacterSpeed = 0
horizontalCharacterSpeed -= traction
```

Traction is applied each frame if launch speed is greater than 0

After these calculations character position is calculated each frame
```
horizontal_position += horizontalLaunchSpeed + horizontalCharacterSpeed
vertical_position += verticalLaunchSpeed + verticalCharacterSpeed
```