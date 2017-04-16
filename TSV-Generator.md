Using the TSV Generator you can create data tables with knockback results for various cases such as using all moves on a certain character at certain percentage or use a move on all characters with different rage multiplier and many other cases you input with the options available

This data can be used in additional data processing tools (such as R, Excel and others), this wiki page will describe the table format the application gives as a file and an explanation about the columns values

## Limitations

There are some limitations in the app such as maximum amount of rows that can be generated per click which can limit usage due to client performance

_Maximum number of rows that can be made using the Calculate and store button is **100,000**_

_However you can store more than 100,000 rows in a session and download them in a single file_

An alert window should appear indicating this when attempting to generate a huge amount of calculations, however you can store calculations and download them in a single file

* Separate percentage iterations using smaller intervals
* Apply knockback modifiers manually and generate 3 times
* Generate per character/move/staleness

## Format

As the app name implies the generated file is a .tsv file (tab separated values), each column is separated by a tab `\t` and each row by a new line `\n`

## Columns

### Character data

* **attacker**: Attacker character name
* **attacker_modifier**: Attacker modifier name
* **attacker_name**: Attacker name as displayed in the calculator "name (modifier name)"
* **target**: Target character name
* **target_modifier**: Target modifier name
* **target_name**: Target name as displayed in the calculator "name (modifier name)"
* **attacker_percent**: Attacker percentage
* **rage**: Rage multiplier calculated with the attacker percentage
* **target_percent**: Target percentage

### Move data

* **move**: Move's name
* **move_base_damage**: Move's base damage
* **charge_frames**: Amount of frames the move was charged
* **base_damage**: Move's base damage with smash/special charge
* **damage**: Damage dealt to the target after modifiers and staleness
* **staleness**: Amount of times the move was on the staleness queue, the value -1 is used for ignored staleness
* **staleness_multiplier**: Damage multiplier applied by staleness
* **aura**: Aura damage multiplier, this value is empty when attacker is not Lucario
* **stock_difference**: Stock difference used, this value is empty when attacker is not Lucario
* **angle**: Move's angle
* **bkb**: Move's BKB/WBKB
* **kbg**: Move's KBG
* **is_wbkb**: True if move uses WBKB, false if it uses BKB

### Knockback data

* **kb_modifier**: Name of knockback modifier
* **kb_multiplier**: Knockback modifier multiplier
* **kb**: Knockback calculated
* **kb_x**: Horizontal component of kb
* **kb_y**:  Vertical component of kb
* **di_lsi_angle**: Angle the target DI/LSI
* **launch_angle**: Angle the target was launched affected by DI
* **hitstun**: Amount of frames the target is in hitstun
* **tumble**: true if target enters tumble, false if not
* **can_jab_lock**: true if the target can be jab locked, false if not
* **lsi_multiplier**: Multiplier caused by LSI
* **hit_frame**: Earliest frame the move hitbox is active, if it doesn't have one (like throws) it is set to 1
* **faf**: Move's FAF, if it doesn't have one it is set to 0
* **horizontal_launch_speed**: Horizontal launch speed
* **vertical_launch_speed**: Vertical launch speed

### Distance data
*Note: These values are empty with moves that have special angles (higher than 361)*

* **horizontal_distance**: Non-negative value of horizontal distance travelled while in hitstun
* **vertical_distance**: Non-negative value of vertical distance travelled while in hitstun
* **x_position**: Horizontal position the target will be after hitstun, can be negative depending on the launch angle
* **y_position**: Vertical position the target will be after hitstun, can be negative depending on the launch angle