## Introduction

SDI (Smash Directional Influence) is a mechanic in Smash where a character on hitlag can move before being launched with hitstun, this allows the character to escape combos and/or improve survivability by changing initial launch position to somewhere farther to the blast zones

### Formulas

### Stick sensitivity

Game stores stick position values as a byte which goes from -127 to 128, negative values represent left for the horizontal axis (X axis) and down for the vertical axis (Y axis), positive values represent right for X axis and up for Y axis.

This byte values are then converted to float values by dividing them with the sensitivity scale parameter 118

```
stick X = Stick X position / 118
stick Y = Stick Y position / 118
```

If a value is higher than 1 or lower than -1 it is set to 1 or -1 respectively

Also due to deadzones if the value is lower than is between -0.2 and 0.2 it is set to 0

### Stick sensitivity distance

Stick sensitivity distance is the distance of the stick from the center, which is obtained with the formula

```
sqrt( (stickX ^ 2) + (stickY ^ 2) )
```

### SDI conditions

#### Game conditions

* Character is in hitlag caused by a hitbox (Throw's hitlag cannot be SDI'd), moves without hitlag (Hitlag multiplier = 0 or have hitlag disabled) cannot be SDI'd
* Cannot SDI downwards if character was grounded when hit

#### Stick conditions

Before going with the SDI distance formula there are some conditions for being able to SDI on a certain frame

* Stick sensitivity distance is higher or equal than 0.7, the following pic highlights these positions with gray color

[[img/sdi-stick.png]]

* Previous frame stick horizontal or vertical axis sensitivity was 0 or had a different sign

The game stores the previous frame stick values and uses them to compare them with the current frame values, this enables you to SDI up-right after SDI'ing up

```
Previous frame
X=0, Y=1

Current frame
X=0.769231, Y=0.769231

Can SDI
```

However you cannot SDI up again after SDI'ing up-right
```
Previous frame
X=0.769231, Y=0.769231

Current frame
X=0,Y=1

Can't SDI, but you will be able to SDI up-right again next frame
```

It also enables you to SDI on two corners repeatedly (mostly seen on quarter-circle SDI), the next example shows switching from SDI'ing up-left to SDI'ing up-right

```
Previous frame
X=-0.769231, Y=0.769231

Current frame
X=0.769231, Y=0.769231

Can SDI
```


Seeing these conditions on a visual

[[img/sdi-conditions.png]]


* When you SDI on a blue area you can SDI to any area (red or blue) the next frame
* When you SDI on a red area you can SDI to another red area on the next frame, but you won't be able to SDI on a blue one

#### Shield SDI conditions
* Possible only during shield hitlag
* Cannot SDI upwards nor downwards, because of this you need to reset stick to neutral position to SDI to the same side again (vertical stick sensitivity ignored)

### SDI distance formula

```
distanceX = stickX * 2 * SDI multiplier
distanceY = stickY * 2 * SDI multiplier
```

### ASDI distance formula

```
distanceX = stickX * (2 * 0.65) * SDI multiplier
distanceY = stickY * (2 * 0.65) * SDI multiplier
```

### Shield SDI distance formula

```
distanceX = stickX * (2 * 0.66) * SDI multiplier
distanceY = stickY * (2 * 0.66) * SDI multiplier
```

## Controller variance

So there is SDI distance variance due to stick sensitivity being used? Yes

SDI distance is different between controllers, just like DI/LSI which makes Wiimotes have max SDI distance on up-left, up-right, down-left and down-right inputs. However due to how small SDI distance is it doesn't affect a lot (unless the move has a high SDI multiplier)

## Which is the best SDI?

Well it depends on the situation you are considering for the direction, for getting the maximum SDI distance you should alternate between the up-left, up-right, down-left and down-right corners for SDI

Why? Even if you don't get max SDI distance (unless you use Wiimote) you can move every frame and not be limited to SDI every 2 frames which gives more distance to a specific direction

```
2 * (2 * (0.769231) * SDI multiplier) > 2 * SDI multiplier
```

For Shield SDI just flick the stick left/right and reset it to neutral position repeatedly