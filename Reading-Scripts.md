This page is to explain how Animcmd scripts can be read on the script viewer and related web apps

* [Script Viewer](http://rubendal.github.io/Sm4sh-Calculator/scripts.html)
* [Script Diff Viewer](http://rubendal.github.io/Sm4sh-Calculator/scriptdiff.html)
* [Script Search](http://rubendal.github.io/Sm4sh-Calculator/scriptsearch.html)

### Script name

Script names are obtained from animation names where the script CRC32 hash matches the animation name CRC32 hash, in case it doesn't have a name it will show the hash

| Name | Move |
| --- | --- |
| Attack11 | Jab 1 |
| Attack12 | Jab 2 |
| Attack13 | Jab 3 |
| Attack100 | Rapid Jab |
| Attack100End | Rapid Jab Finisher |
| AttackS3/AttackS3S | Ftilt |
| AttackS3Hi | Ftilt (Angled up) |
| AttackS3Lw | Ftilt (Angled down) |
| AttackHi3 | Utilt |
| AttackLw3 | Dtilt |
| AttackS4/AttackS4S | Fsmash |
| AttackS4Hi | Fsmash (Angled up) |
| AttackS4Lw | Fsmash (Angled down) |
| AttackHi4 | Usmash |
| AttackLw4 | Dsmash |
| AttackAirN | Nair |
| AttackAirF | Fair |
| AttackAirB | Bair |
| AttackAirHi | Uair |
| AttackAirLw | Dair |
| Catch | Grab |
| CatchAttack | Pummel |
| CatchDash | Dash Grab |
| CatchTurn | Pivot Grab |
| SpecialN | Neutral Special |
| SpecialS | Side Special |
| SpecialHi | Up Special |
| SpecialLw | Down Special |



### Script example

This example is Mario's Jab 1 script (Attack11)
```
Asynchronous_Timer(Frames=2)
Hitbox(ID=0x0, Part=0x0, Bone=0xF, Damage=2.5, Angle=361, KBG=100, WBKB=15, BKB=0, Size=3, X=1.2, Y=0, Z=0, Effect=0x0, Trip=0, Hitlag=1, SDI=1, Clang=0x1, Rebound=0x1, ShieldDamage=0, SFXLevel=0x0, SFX=0x1, Ground/Air=0x3, Direct/Indirect=0x1, Type=0x4)
Hitbox(ID=0x1, Part=0x0, Bone=0xD, Damage=2.5, Angle=361, KBG=100, WBKB=10, BKB=0, Size=1.5, X=0, Y=0, Z=0, Effect=0x0, Trip=0, Hitlag=1, SDI=1, Clang=0x1, Rebound=0x1, ShieldDamage=0, SFXLevel=0x0, SFX=0x1, Ground/Air=0x3, Direct/Indirect=0x1, Type=0x4)
Hitbox(ID=0x2, Part=0x0, Bone=0x10, Damage=2.5, Angle=80, KBG=100, WBKB=15, BKB=0, Size=4, X=3.3, Y=0, Z=0, Effect=0x0, Trip=0, Hitlag=1, SDI=1, Clang=0x1, Rebound=0x1, ShieldDamage=0, SFXLevel=0x0, SFX=0x1, Ground/Air=0x3, Direct/Indirect=0x1, Type=0x4)
Asynchronous_Timer(Frames=4)
Remove_All_Hitboxes()
Asynchronous_Timer(Frames=7)
Bit_Variable_Set(Variable=0x2100000D)
Asynchronous_Timer(Frames=10)
Bit_Variable_Set(Variable=0x21000013)
Script_End()
```

Each line is an event (before the parenthesis) and it may include some values inside, these are comma separated and they have the format `Tag=Value`

```Asynchronous_Timer(Frames=2)```

Asynchronous_Timer is a timer event, which makes script execution stop until the frame specified is reached in-game, scripts start on frame 1 so it will wait one more frame before executing the next line

```Hitbox(ID=0x0, Part=0x0, Bone=0xF, Damage=2.5, Angle=361, KBG=100, WBKB=15, BKB=0, Size=3, X=1.2, Y=0, Z=0, Effect=0x0, Trip=0, Hitlag=1, SDI=1, Clang=0x1, Rebound=0x1, ShieldDamage=0, SFXLevel=0x0, SFX=0x1, Ground/Air=0x3, Direct/Indirect=0x1, Type=0x4)```

This is a hitbox that will start on frame 2, has ID = 0 so it has the highest priority, it deals 2.5 damage, launches at an angle of 361°... well you get the point, known values are tagged so you can read them and get hitbox data

```
Asynchronous_Timer(Frames=4)
Remove_All_Hitboxes()
```

This two lines indicate that on frame 4 it will remove all hitboxes, so the three hitboxes declared above will only be active frames 2-3, on this frame they are removed

```
Asynchronous_Timer(Frames=7)
Bit_Variable_Set(Variable=0x2100000D)
Asynchronous_Timer(Frames=10)
Bit_Variable_Set(Variable=0x21000013)
```

`Bit_Variable_Set` is an event which activates a bit flag on game memory, which is used for a lot of stuff, they can indicate autocancel frames for aerials, IASA frames for jabs and some specials and fsmashes, when smash attacks charges begin or other stuff. `Bit_Variable_Clear` is used to remove it

```Script_End()```

Marks the end of the script

### Notable events descriptions

While there are a lot of events these are the most important ones you should need to understand to read scripts correctly

Note: events with format unk_XXXXXXXX are non-tagged events which have a XXXXXXXX hash

#### Timers

| Event | Description |
| --- | --- |
| Asynchronous_Timer | Stops script execution until frame specified is reached |
| Synchronous_Timer | Stops script execution until the amount of frames specified passes |

#### Frame Speed Modifiers

Change frame speed which makes animations faster or slower

| Event | Description |
| --- | --- |
| Frame_Speed_Multiplier | Sets frame speed to value specified |
| Set_Frame_Duration | Sets frame speed to 1/value specified |
| unk_B2E91D0C | Sets frame speed to 1/value specified (used on Bayo scripts) |

#### Hitboxes

| Event | Description |
| --- | --- |
| Hitbox | Defines a hitbox for damaging opponents |
| Special_Hitbox | A hitbox with additional parameters such as Reflectable, Absorbable and DisableHitlag flags |
| Extended_Hitbox | A hitbox that is stretched to a second point with 3 additional values, they don't interpolate |
| Extended_Special_Hitbox | A hitbox that has additional parameters and is stretched to a second point with 3 additional values, they don't interpolate |
| Collateral_Hitbox | A hitbox that cannot damage the character that is being thrown |
| Extended_Collateral_Hitbox | A hitbox that cannot damage the character that is being thrown which is stretched to a second point with 3 additional values, they don't interpolate |
| Special_Hitbox2 | A special hitbox that has an additional parameter compared to Special_Hitbox |
| Set_Weight_All_Hitboxes | Adds the Set Weight flag to hitboxes declared before, doesn't work on throws |
| Set_Weight_Hitbox | Adds the Set Weight flag to hitbox ID declared before, doesn't work on throws |
| Set_Weight_Gravity_FallSpeed_All_Hitboxes | Adds the Set Weight/Gravity/Fall speed flag to hitboxes declared before, doesn't work on throws |
| Set_Weight_Gravity_FallSpeed_Hitbox | Adds the Set Weight/Gravity/Fall speed flag to hitbox ID declared before, doesn't work on throws |
| Delete_Hitbox | Removes hitbox with specified ID |
| Remove_All_Hitboxes | Removes all active hitboxes |

#### Grabs/Throws

| Event | Description |
| --- | --- |
| Grab_Collision  | Defines a grabbox used to grab opponents |
| Extended_Grab_Collision  | A grabbox that is stretched to a second point with 3 additional values |
| Grab_Collision2 | A grabbox with an additional parameter |
| Extended_Grab_Collision2 | An extended grabbox with an additional parameter |
| Delete_Catch_Collision | Removes grabbox with specified ID |
| Terminate_Grab_Collisions | Removes all active grabboxes |
| Throw_Specifier | Specifies throw data like damage, angle, BKB, KBG and Effect with an Throw ID |
| Throw_Specifier2 | Specifies a throw just like Throw_Specifier but it adds an additional parameter |
| Throw_Applier | Applies the throw with the specified ID |