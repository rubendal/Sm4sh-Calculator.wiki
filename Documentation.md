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

### Aura

For equal stocks:

If Lucario's percent is <= 70
```
aura = (66 + ((17.0 / 35.0) * percent)) / 100
```

If Lucario's percent is higher than 70 and <= 190
```
aura = (100 + ((7.0 / 12.0) * (percent - 70))) / 100
```

After 190%, aura = 1.7

For stock difference [read this](https://docs.google.com/document/d/1EJv_tsdvR8pF4OY5BM9duHh-4J7vU76HbwfGZCDuVZg/edit)

### Knockback
On training mode: staleness = 1, rage = 1

base_damage = Move base damage * smash charge multiplier * aura multiplier

damage = base_damage * attacker damage dealt multiplier * target damage received multiplier

r = Knockback multiplier, 0.85 for crouch cancel, 1.2 for interrupted smash attack charge, 1 for anything else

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

Add +1 if the attack causes tumble but not cause reeling effect

Add +1 if hit with an electric attack

### Shield damage
*In-game param: fighter_param_common, name 202, value: 1.19*
```
shieldDamage = ((base_damage * attacker damage dealt multiplier) + move shield damage) * 1.19
```

### Shield stun
In-game, last frame is actionable on powershield or OoS
```
shieldStun = floor((Damage * 0.58 * ProjectileMult * PowershieldMult) + 3)
```

Real frames
```
shieldStun = floor((Damage * 0.58 * ProjectileMult * PowershieldMult) + 3) - 1
```

ProjectileMult = 0.5 if attack is a projectile, 1 otherwise

PowershieldMult = 0.66 if attack was powershielded, 1 otherwise

### Shield pushback
```
pushback = max(((damage * 0.58 * projectileMult * powershieldMult) + 4) * 0.09 * powershieldMult2, 1.3)
```

ProjectileMult = 0.5 if attack is a projectile, 1 otherwise

PowershieldMult = 0.66 if attack was powershielded, 1 otherwise

PowershieldMult2 = 0.15 if attack was powershielded, 1 otherwise

Value is capped to 1.3

### Attacker shield pushback
```
pushback = (damage * 0.04) + 0.025
```

On projectiles this is 0, doesn't have a cap like opponent shield pushback and isn't affected by powershield


### Launch Speed
*In-game param: battle_object, group 0, name 21, value: 0.03*
```
launchSpeed = knockback * 0.03
```

## Mechanics

### Tumble
*In-game param: battle_object, group 0, name 14, value: 32*

When hitstun > 32 frames the target will enter tumble animation, note that in game non-floored value is used so KB = 80 which gives 32 hitstun frames will not cause tumble

As a result when an attack deals more than 80 KB the target will enter tumble

### Aura mechanic
Aura is a unique mechanic for Lucario in which all of his moves damage is affected by it

This mechanic uses two multipliers one (obtained with the formula above) is affected by Lucario's percent, the other one is affected by if the game is singles or doubles and Lucario's stock difference
```
damage = base_damage * f(auraMultiplier * auraStockDifferenceMultiplier)
f() is a function to determine if the auraMultiplier * auraStockDifferenceMultiplier value is used or if the minimum/maximum aura multipliers are used
Default minimum and maximum aura are 0.6 and 1.7
```

When stock difference is 0, auraStockDifferenceMultiplier = 1 in singles and doubles

In singles [(Data by @KuroganeHammer, @A2E_smash and @Rmenaut )](https://twitter.com/KuroganeHammer/status/784017200721965057)

| Stock difference | Multiplier | Minimum aura | Maximum aura |
| --- | --- | --- | --- |
| +2 | 0.8 | --- | 1.36 |
| +1 | 0.8888 | --- | 1.51 |
| -1 | 1.142 | 0.753 | 1.8 |
| -2 | 1.3333 | 0.88 | 1.8 |

In doubles [(Data from @KuroganeHammer)](https://twitter.com/KuroganeHammer/status/784372918331383808)

| Stock difference | Multiplier | Minimum aura | Maximum aura |
| --- | --- | --- | --- |
| +2 | 0.6333 | --- | 1.076 |
| +1 | 0.8 | --- | 1.36 |
| -1 | 1.3333 | 0.88 | 1.8 |
| -2 | 2 | 1.32 | 1.8 |

The f() function checks if the result from auraMultiplier * auraStockDifferenceMultiplier is between the minimum and maximum multipliers based on the game mode and the stock difference

```
If minimum aura <= auraMultiplier * auraStockDifferenceMultiplier <= maximum aura, then it returns auraMultiplier * auraStockDifferenceMultiplier
If auraMultiplier * auraStockDifferenceMultiplier < minimum aura then it returns the minimum aura multiplier
If auraMultiplier * auraStockDifferenceMultiplier > maximum aura then it returns the maximum aura multiplier
```


### Jab lock
Jab lock mechanic: During non-teched tumble bouncing with a surface, the attacker has 25 frames to hit the target with a move that:

* Doesn't cause tumble
* Launches opponent on a non-positive vertical direction (pure horizontal knockback or spikes) on flat ground

This can be used 3 times in a row, the target will be forced to standard get up and cannot use other get up options

Some examples of these cases:
* 361 angle moves that deal less than 60 KB (below 60 KB these attacks have a launch angle of 0 degrees)
* Spikes that deal less or equal than 80 KB
* Moves with angle 0 or 180 degrees

### DI
DI or Directional Influence is used to change the launch angle before being launched, it uses the angle the control stick is held at the last frame of hitlag and requires the attack to cause tumble

*In-game param: fighter_param_common, name 282, value: 0.17*
```
Angles in radians
launchAngle = moveAngle + (0.17 * sin(stickAngle-moveAngle))

Angles in degrees
launchAngle = moveAngle + (9.74 * sin(stickAngle-moveAngle))
```

### Gravity launch speed boost (Gravity boost)
Vertical knockback is affected by gravity if the target enters tumble, the formula increase vertical launch speed

*In-game param: fighter_param_common, name 280, value: 0.075*

*In-game param: fighter_param_common, name 281, value: 5*
```
gravityBoost = 5 * (gravity - 0.075)
```

### LSI
LSI or Launch Speed Influence is used to increase or decrease the initial launch speed, like DI it uses the angle the control stick is held at the last frame of hitlag and requires the attack to cause tumble. Previously it was known as Vectoring.

It was changed in patch 1.0.4 and makes certain angles impossible to LSI 

It affects both horizontal and vertical launch speeds however it uses the different multipliers when holding upwards or downwards

Launch angles (after DI angle change and gravity boost) between 65°-115° and 245°-295° cannot be LSI'd

*In-game param: fighter_param_common, name 283, value: 1.095*

*In-game param: fighter_param_common, name 284, value: 0.92*
```
Between 0 and 180
1 + ((1.095 - 1) * sin(angle))

Between 180 and 360
1 + ((1 - 0.92) * sin(angle))
```

Since the formula increases launch speed directly instead of knockback, hitstun isn't affected. It affects launch angle though so LSI can be affected

### Knockback, speed and distance launched
Knockback can be seen as a force vector that launches the target, the higher the knockback the speed the target is launched is faster and the distance travelled increases

In-game there can be seen two types of speeds that affect the target position per frame
* Character speed: affected by directional inputs, attacks, gravity and fall speed
* Launch speed: used when being launched

When hit, the target enters hitlag and makes character speed = 0, during hitstun you cannot change character speed using inputs but gravity will be used each frame when not grounded

Launch speed is calculated with the launch speed formula using the horizontal and vertical component of knockback
```
horizontalLaunchSpeed = (knockback * cos(launchAngle) * 0.03) * LSI
verticalLaunchSpeed = ((((knockback * sin(launchAngle)) * 0.03)) * LSI) + gravityBoost
```

Launch speed decreases each frame using a decay value until speed equals 0 or the character enters an input out of hitstun

*In-game param: fighter_param_common, name 290, value: 0.051*
```
horizontalLaunchSpeed -=  0.051 * cos(launchAngle)
verticalLaunchSpeed -= 0.051 * sin(launchAngle)
```

Gravity and fall speed are added if character is in the air, it uses the following formula
```
verticalCharacterSpeed -= gravity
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

### Hitstun cancelling
Unlike Brawl's hitstun cancelling where there was a fixed frame you can attack or airdodge out of hitstun, there are four parameters that determine the hitstun cancelling frame in Smash 4, two for aerials and two for airdodges

The first parameter determines the first possible frame you can hitstun cancel, for aerials it is 45 and for airdodges 40, in-game the airdodge would come out on frame 41 and the aerial on frame 46

*In-game param: fighter_param_common, name 254, value: 45*

*In-game param: fighter_param_common, name 256, value: 40*

The second parameter determines the maximum launch speed the character needs to have to be able to hitstun cancel, which is 2 for aerials and 2.5 for airdodges

*In-game param: fighter_param_common, name 255, value: 2*

*In-game param: fighter_param_common, name 257, value: 2.5*

If these two conditions are true then you can hitstun cancel

To calculate it you must use the horizontal and vertical launch speed calculations per frame, a counter for the current frame and the total launch speed using the following formula
```
//Per frame
currentFrame += 1
horizontalLaunchSpeed -=  0.051 * cos(launchAngle)
verticalLaunchSpeed -= 0.051 * sin(launchAngle)
launchSpeed = sqrt(pow(horizontalLaunchSpeed, 2) + pow(verticalLaunchSpeed, 2))
```

If launch speed is less or equal than 2.5 for airdodges or 2 for aerials then you can obtain the frame you can hitstun cancel with the next operations

```
For airdodges
max(currentFrame + 1, 41)

For aerials
max(currentFrame + 1, 46)
```

Electric attacks add one additional frame to the first possible frame

```
For airdodges
max(currentFrame + 1, 42)

For aerials
max(currentFrame + 1, 47)
```