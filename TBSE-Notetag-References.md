Note tag references you can use in TBSE

# Table of Contents
* 1 `<tbse motion: name>`
* 2 `<tbse {motionname}: name>`
* 3 `<counter skill: id>`
* 4 `<animated: sheetname>`
* 5 `<animation: id>`
* 6 `<flip>`

## 1 `<tbse motion: name>`

This determines the motion name to play when requested. 

Applicable in:

* Skill Database
* Item Database
* State Database (Overriding idle motion)

For skill and item database usage, please refer to [creating item and skill action](https://github.com/theoallen/RMMZ/wiki/TBSE-Getting-Started#33-creating-item--skill-action)

## 2 `<tbse {motionname}: name>` 

This tag is to override the default motion.

Applicable in:

* Actor database
* Enemy database (when you're using animated enemy)

Usage: Refers to [Overriding motion](https://github.com/theoallen/RMMZ/wiki/TBSE-Motion-List#overriding-motion)

## 3 `<counter skill: id>` 

Determine the skill to use when a counterattack is triggered.

Applicable in:

* Actor database
* Enemy database

## 4 `<animated: sheetname>`

Applicable in:

* Enemy database

... A comprehensive guide is under construction ...

## 5 `<animation: id>`

Play an overlay looping animation when a battler is under a status effect that has this tag. Replace `id` with the animation id. For example `<animation: 23>`

![state anim](https://i.imgur.com/7FyMmar.gif)

Applicable in:

* State database

## 6 `<flip>`

Flip the enemy sprite. For example, you want to make the enemy version of the actor that uses the same sprite. You don't need to duplicate the sprite and flip it. Instead, you can just put the `<flip>` tag in the enemy database.

Applicable in:

* Enemy database