### Note: current calculator version doesn't use these operations, they will be added on a future update since some functionality is affected like best DI calculation on KO calculator

## Introduction

DI and LSI was thought to work based on stick angle and the opponent's launch angle, however based on recent research on MSC it was found that it uses stick values and opponent's launch speed to calculate the angle variation for DI and stick vertical position for LSI.

In this page formulas for stick sensitivity, DI and LSI are explained (also leaving at the end the MSC script with some comments of the operations) and some explanations of how stick input are read

## Formulas

### Stick sensitivity

Game stores stick position values as a byte which goes from -127 to 128, negative values represent left for the horizontal axis (X axis) and down for the vertical axis (Y axis), positive values represent right for X axis and up for Y axis.

This byte values are then converted to float values by dividing them with the sensitivity scale parameter 118

```
stick X = Stick X position / 118
stick Y = Stick Y position / 118
```

If a value is higher than 1 or lower than -1 it is set to 1 or -1 respectively

Also due to deadzones if the value is lower than is between -0.2 and 0.2 it is set to 0

### DI

Conditions for DI:
* Stick X and Y aren't 0
* The opponent's kinetic handler is in the air (the opponent doesn't slide on the ground after hitlag) and the attack causes tumble
* Launch angle is greater than 0.17 rad

```
atan2(vertical launch speed, horizontal launch speed) ± 0.19 * abs(stick X * vertical launch speed - stick Y * horizontal launch speed) / launch speed

Minus sign used when (stick Y * horizontal launch speed - stick X * vertical launch speed) < 0

Plus sign used when (stick Y * horizontal launch speed - stick X * vertical launch speed) >= 0
```

| Variable/Function | Value |
| --- | --- |
| launch speed | Total launch speed (KB * 0.03) |
| vertical launch speed | Vertical component of launch speed ( (KB * 0.03) * sin(angle)) |
| horizontal launch speed | Horizontal component of launch speed ( (KB * 0.03) * cos(angle)) |
| stick X | Control stick X position sensitivity value |
| stick Y | Control stick Y position sensitivity value |
| abs | Absolute value function |
| atan2(y,x) | Multi-valued inverse tangent, simple summary of what it does: it gives the angle of the line from point (0,0) to point (x,y) on radians |

### LSI

Conditions for LSI:
* Same conditions as DI
* Launch angle is not between 65°-115° nor 245°-295°

```
If stick Y > 0
1 + (1.095 - 1) * stick Y

If stick Y < 0
1 - (1 - 0.92) * -(stick Y)
```


## Controller's stick inputs

Of all controllers usable on Smash, the Wiimote (and Smashbox) use digital inputs for the control stick, while the rest are analog

Analog sticks work can have different X and Y positions that go from -127 to 128 on X and Y which can be seen as a Cartesian coordinate system with the stick position as a point on it

[[img/stick.png]]

If the stick position is inside the green box (which represents the vertical deadzone) then the stick Y sensitivity value is 0, same applies to the blue box (horizontal deadzone) but for the stick X sensitivity value

The inner red square represents the 118 sensitivity scale value which makes all values between the two red squares equal 1 or -1 stick sensitivity

The black circle represents a controller stick gate, stick cannot go to points outside of it

Meanwhile digital inputs can only have 9 different combination of values, shown as the red dots on the following visualization

[[img/stick-digital-input.png]]

## Controller variance on DI/LSI

Up/Down/In/Out DI doesn't have variance regardless of controller, all controllers can reach -1/1 stick sensitivity values on X ***or*** Y

Wiimotes reach both -1/1 values on diagonal DI since they are limited to those values, this allows them to use max LSI multipliers all the time when it's possible if they hold up or down and is impossible to do with analog sticks which have that limitation due to the stick gate, positions the stick can't use are grayed out on the visualization

[[img/stick-impossible-positions.png]]

This makes analog sticks unable to use those position combinations which could affect survivability, but that's not all, controllers also have different stick gates which can affect this as well, if the stick gate is smaller then stick positions will be more limited (which could be the case for GC controllers) and not using higher values would limit both DI and LSI

This makes Wiimotes being able to DI and LSI certain moves way better than analog sticks however when DI isn't required to be **completely** diagonal analog sticks can work better, still analog sticks vary between themselves (3DS, Nunchuck, Pro controller, Classic controller and GameCube controller) and from tests done GC controllers could have more limits on stick positions than the other ones


### DI/LSI MSC script_885 (with comments)
```
        begin 0x0, 0x11
        pushVar. 0x1, 0x30 # stick X
        floatVarSet 0x0, 0x0 # LocalVar0
        pushVar. 0x1, 0x20 # stick Y
        floatVarSet 0x0, 0x1 # LocalVar1
        pushVar. 0x0, 0x0
        pushInt. 0x0
        floatLessOrEqual. # stickX <= 0
        ifNot loc_33 # if stickX <= 0 is false
        pushVar. 0x0, 0x1
        pushInt. 0x0
        floatLessOrEqual. # Mislabeled Not equal, stickY != 0
        if loc_3D

loc_33:
        pushInt. 0x1
        else loc_42

loc_3D:
        pushInt. 0x0 # Push 0 if stick X and Y are 0

loc_42:
        if loc_2CB
        pushInt. 0x4
        pushInt. 0x4
        sys. 0x2, 0x10 # Kinetic handler 
        pushInt. 0x0
        equals. # Kinetic handler == 0 (Is in air)
        if loc_60
        return_7 

loc_60:
        pushInt. 0x4
        pushInt. 0x4
        sys. 0x2, 0x11 # Launch speed X
        floatVarSet 0x0, 0x2
        pushInt. 0x5
        pushInt. 0x4
        sys. 0x2, 0x11 # Launch speed Y
        floatVarSet 0x0, 0x3
        pushInt. 0x0
        floatVarSet 0x0, 0x4 # 0
        pushInt. 0x3
        pushInt. 0x4
        sys. 0x2, 0x11 # Launch speed
        floatVarSet 0x0, 0x5
        pushVar. 0x0, 0x5
        pushInt. 0x3727c5ac # 0.00001
        floatLess. # Launch speed < 0.00001
        if loc_AC
        return_7 

loc_AC:
        pushInt. 0x0
        pushInt. 0x200011a # param DI angle change (0.17 rad = ~9.74°)
        sys. 0x2, 0x17 # Get variable
        floatVarSet 0x0, 0x6
        pushInt. 0x1
        try. loc_D2
        pushVar. 0x0, 0x3
        pushInt. script_13 # abs(launch speed Y)
        callFunc 0x1

loc_D2:
        try. loc_E2
        pushVar. 0x0, 0x2
        pushInt. script_13 # abs(launch speed X)
        callFunc 0x1

loc_E2:
        sys. 0x3, 0xa # atan2(abs(launch speed y),abs(launch speed x))
        pushVar. 0x0, 0x6
        floatEqual. # atan2(abs(launch speed y),abs(launch speed x)) > DI angle change param
        if loc_2CB
        pushInt. 0x1
        pushVar. 0x0, 0x3
        pushVar. 0x0, 0x2
        sys. 0x3, 0xa # atan2(launch speed y,launch speed x)
        floatVarSet 0x0, 0x7
        try. loc_123
        pushVar. 0x0, 0x3
        pushVar. 0x0, 0x0
        multf. # stick X * launch speed Y
        pushVar. 0x0, 0x2
        negf. # -stickY
        pushVar. 0x0, 0x1 # launch speed X
        multf. #-stickY * launch speed X
        addf. # stick X * launch speed Y + (-stickY * launch speed X)
        pushInt. script_13 # abs(stick X * launch speed Y + (-stickY * launch speed X))
        callFunc 0x1

loc_123:
        pushVar. 0x0, 0x5
        divf. 
        floatVarSet 0x0, 0x8 # stick X * launch speed Y + (-stickY * launch speed X) / launch speed
        pushVar. 0x0, 0x2
        pushVar. 0x0, 0x1
        multf. # stick Y * launch speed X
        pushVar. 0x0, 0x3
        pushVar. 0x0, 0x0 # stick X * launch speed Y
        multf. 
        subf. # stick Y * launch speed X - stick X * launch speed Y
        floatVarSet 0x0, 0x9
        pushVar. 0x0, 0x9
        pushInt. 0x0
        floatLess. # var9 < 0
        if loc_15B
        pushVar. 0x0, 0x8
        negf. 
        floatVarSet 0x0, 0x8 # -var8

loc_15B:
        pushVar. 0x0, 0x6
        pushVar. 0x0, 0x8 
        multf. # DI angle change * var8
        float+= 0x0, 0x7 # += atan2(launch speed y,launch speed x)
        pushVar. 0x0, 0x7
        pushInt. 0xb4 #180
        intToFloat 0x0
        multf. 
        pushInt. 0x40490fdb # 3.1415 (PI)
        divf. 
        floatVarSet 0x0, 0xa # convert radians to degrees
        try. loc_18E
        pushVar. 0x0, 0xa
        pushInt. script_13 # abs(degrees), so it's between 0-180
        callFunc 0x1

loc_18E:
        floatVarSet 0x0, 0xa
        pushInt. 0x41c80000 # 25
        floatVarSet 0x0, 0xb
        pushVar. 0x0, 0xa
        pushInt. 0x42b40000 #90
        pushVar. 0x0, 0xb
        subf. # 90 - 25 = 65
        floatNotEqual.  # abs(degrees) <= 65
        ifNot loc_1C3
        pushVar. 0x0, 0xa
        pushInt. 0x42b40000 # 90
        pushVar. 0x0, 0xb
        addf.  # 25 + 90 = 115
        floatGreaterOrEqual. # abs(degrees) >= 115
        if loc_1CD

loc_1C3:
        pushInt. 0x1 # LSI = 1
        else loc_1D2

loc_1CD:
        pushInt. 0x0

loc_1D2: #LSI
        if loc_291
        pushInt. 0x3f800000 # 1
        floatVarSet 0x0, 0xc
        pushInt. 0x0
        pushInt. 0x200011b
        sys. 0x2, 0x17 # Upward LSI param
        floatVarSet 0x0, 0xd
        pushInt. 0x0
        pushInt. 0x200011c
        sys. 0x2, 0x17 # Downward LSI param
        floatVarSet 0x0, 0xe
        pushVar. 0x0, 0x1
        pushInt. 0x0
        floatEqual. # Stick Y > 0
        if loc_22F
        pushVar. 0x0, 0xd
        pushInt. 0x3f800000 # 1
        subf. # 1.095 - 1
        pushVar. 0x0, 0x1
        multf. #stick Y * (1.095 - 1)
        pushInt. 0x3f800000 # 1
        addf. 1 + (stick Y * (1.095 - 1))
        floatVarSet 0x0, 0xc
        else loc_258

loc_22F:
        pushVar. 0x0, 0x1 # stick Y
        pushInt. 0x0
        floatLess. # stick Y < 0
        if loc_258
        pushInt. 0x3f800000 # 1
        pushInt. 0x3f800000 # 1
        pushVar. 0x0, 0xe # Downward LSI
        subf.  # 1 - 0.92
        pushVar. 0x0, 0x1 # stick Y
        negf. # -stick Y (positive)
        multf. # -stick Y * (1 - 0.92)
        subf. 1 - (-stick Y * (1 - 0.92))
        floatVarSet 0x0, 0xc

loc_258:
        pushVar. 0x0, 0xc # LSI
        pushVar. 0x0, 0xe # Downward LSI
        floatLess. # LSI < Downward LSI
        if loc_26E
        pushVar. 0x0, 0xe
        floatVarSet 0x0, 0xc # Replace LSI value var with downward LSI

loc_26E:
        pushVar. 0x0, 0xc # LSI
        pushVar. 0x0, 0xd # Upward LSI
        floatEqual.  # LSI > Upward LSI
        if loc_284
        pushVar. 0x0, 0xd
        floatVarSet 0x0, 0xc # LSI = Upward LSI

loc_284:
        pushVar. 0x0, 0x5 # Launch speed
        pushVar. 0x0, 0xc # LSI
        multf. 
        floatVarSet 0x0, 0x5 # Launch speed * LSI

loc_291: # Variable set
        pushVar. 0x0, 0x5 # Launch speed * LSI
        pushInt. 0x4 
        pushVar. 0x0, 0x7 # New angle
        sys. 0x2, 0xa # cos(angle)
        multf. # cos(angle) * Launch speed * LSI
        floatVarSet 0x0, 0xf
        pushVar. 0x0, 0x5 # Launch speed * LSI
        pushInt. 0x5 
        pushVar. 0x0, 0x7 # New angle
        sys. 0x2, 0xa # sin(angle) 
        multf. # sin(angle) * Launch speed * LSI
        floatVarSet 0x0, 0x10
        pushInt. 0xd
        pushVar. 0x0, 0xf
        pushVar. 0x0, 0x10
        sys 0x3, 0x10 # Set launch speed X and Y variables

loc_2CB:
        end 

```