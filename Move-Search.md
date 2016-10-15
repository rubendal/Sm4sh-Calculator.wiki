Move Search applications uses all character move data stored in KH API and allows users to search moves that match certain conditions given by filters

## Basic filters

* Name: Search a move by its name, all moves that contain the characters given in this textbox will be returned (case insensitive)
* Hitbox startup frame: First hitbox active frame
* Hitbox active frame: Specific frame in which the hitbox is active
* FAF: First Actionable Frame
* Landing lag: Amount of frames suffered by landing while using an aerial outside the autocancel intervals
* Autocancel: Specific frame the move can be autocancelled
* Base damage
* Angle
* BKB/WBKB
* KBG
* Weight-based knockback: Search for weight-based knockback moves and/or damage-based moves

All filters except name, Hitbox active frame and Autocancel have filters to search values equal than, lesser than, lesser or equal than, greater than, greater or equal than a specific value or between two values

Some values can be in blank to search those who doesn't have that attribute like FAF or base damage if the move doesn't deal damage

## Advanced filters

The name filter can be used for multiple name conditions or filter by move type or by character

### Search with multiple conditions

* A,B : Gives all moves that include in their name A or B
* A & B : Gives all moves that include in their name A and B
* A ,-B : Gives all moves that include in their name A and not B
* "A" : Gives all moves that exactly match the name A
* A + B : Joins all results from A and B

### Filter by character

Use character:name to filter moves by character, you can also use the previous conditions to filter characters and filter moves

### Filter by type

Use type:moveType to filter moves by move types, you can also use the previous conditions to add filters

* jab : All jabs (Jabs, Rapid Jabs and Rapid Jabs Finishers)
* tilt : All tilts
* dashattack: All dash attacks
* smash : All smash attacks
* aerial : All aerials (including Zair)
* grab : All grabs (Standing, Dash and Pivot grabs)
* throw : All throws (Fthrow, Bthrow, Uthrow, Dthrow)
* taunt : Luigi and Greninja down taunts
* special : All special moves (B moves)
* counter : All moves that counter
* commandgrab : All command grabs
* unblockable : All moves that cannot be shielded (excluding grabs, throws and command grabs)
* windbox : All moves that have windboxes
* multihit : Moves that have multiple hits
* extrashielddamage : Moves that deal additional shield damage 
* weightdependentthrow : Throws that are weight dependent
* spike : Moves that spike (angles between 230 and 310)
* ryutrue : Ryu True specials
* limitbreak : Cloud Limit Break specials

## Special filters

This filters are used to abbreviate character names and fast searching of moves, combos and characters

### Move based filters
* instapin
* fiyur
* knee
* lemons
* nine

### Combo based filters
* toot toot
* hoo hah
* koo pah
* monado purge
* checkmate
* beep boop
* ding dong

### Character abbreviations
_Abbreviations must use **character:** filter prefix_
* zss
* g&w
* rosalina
* ddd (King Dedede)
* dh (Duck Hunt)
* puff
* wft (Wii Fit Trainer)
* alph
* and more...

### Character based filters
_These are character filters and do not use the **character:** filter prefix, can include more than one character_
* 5.99
* dlc
* i'm really feeling it
* and more...

## Advanced name filter examples

* ftilt & up
* up,down & fsmash
* rapid jab,-finisher (rapid jab NOT finisher: all rapid jabs without finisher hitbox)
* type:counter (All counter moves)
* character:pit,character:dark pit ,-type:smash (Pit and Dark Pit moves that aren't smash attacks)
* type:special & type:extrashielddamage (All specials with additional shield damage)
* arm,-character:r.o.b (All moves that have arm in their name excluding R.O.B moves)
* punch & type:unblockable (All moves that have punch in their name and are unblockable)
* character:zss & uair + character:zss & boost kick (ZSS uair and Boost Kick)
* character:diddy kong,-uair & type:aerial + character:mario & type:special (Diddy Kong's aerials except Uair and Mario's special moves)