Note tag references you can use in TBSE

# Table of Contents
* 1 [`<tbse motion: name>`](https://github.com/theoallen/RMMZ/wiki/TBSE-Notetag-References#1-tbse-motion-name)
* 2 [`<tbse {motionname}: name>`](https://github.com/theoallen/RMMZ/wiki/TBSE-Notetag-References#2-tbse-motionname-name)
* 3 [`<counter skill: id>`](https://github.com/theoallen/RMMZ/wiki/TBSE-Notetag-References#3-counter-skill-id)
* 4 [`<animated: sheetname>`](https://github.com/theoallen/RMMZ/wiki/TBSE-Notetag-References#4-animated-sheetname)
* 5 [`<animation: id>`](https://github.com/theoallen/RMMZ/wiki/TBSE-Notetag-References#5-animation-id)
* 6 [`<flip>`](https://github.com/theoallen/RMMZ/wiki/TBSE-Notetag-References#6-flip)

## 1. `<tbse motion: name>`

This determines the motion name to play when requested. 

Applicable in:

* Skill Database
* Item Database
* State Database (Overriding idle motion)

Usage: 

* Refers to [creating item and skill action](https://github.com/theoallen/RMMZ/wiki/TBSE-Getting-Started#33-creating-item--skill-action)
* For state, refers to [overriding motion](https://github.com/theoallen/RMMZ/wiki/TBSE-Motion-List#overriding-motion)

## 2. `<tbse {motionname}: name>` 

This tag is to override the default motion.

Applicable in:

* Actor database
* Enemy database (when you're using animated enemy)

Usage: Refers to [overriding motion](https://github.com/theoallen/RMMZ/wiki/TBSE-Motion-List#overriding-motion)

## 3. `<counter skill: id>` 

![counterAttack](https://i.imgur.com/xj4dJac.gif)

Determine the skill to use when a counterattack is triggered.

Applicable in:

* Actor database
* Enemy database

## 4. `<animated: sheetname>`

![flip battler](https://i.imgur.com/aG5mVUb.gif)

A tag to determine that the enemy is going to use an animated sheet. 

Applicable in:

* Enemy database

Usage:

Use the tag in the enemy database, replace the `sheetname` with the actual sprite sheet name. Refers to these screenshot for clarity

![sv enemy setup 1](https://i.imgur.com/LuBrBSl.jpg)

![sv enemy setup 2](https://i.imgur.com/fOVJYTU.jpg)

## 5. `<animation: id>`

Play an overlay looping animation when a battler is under a status effect that has this tag. Replace `id` with the animation id. For example `<animation: 23>`

![state anim](https://github.com/theoallen/RMMZ/blob/master/Resources/tbse%20state%20anim2.gif?raw=true)

Applicable in:

* State database

## 6. `<flip>`

Flip the sprite. For example, you want to make the enemy version of the actor that uses the same sprite. You don't need to duplicate the sprite and flip it. Instead, you can just put the `<flip>` tag in the enemy database.

Applicable in:

* Actor database
* Enemy database