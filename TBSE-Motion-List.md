# List of motion types

Here is the list of motion types used in TBSE. Motion marked as default motion has the configuration available in the plugin parameter. Motion marked as mandatory means the motion should have animation configured for them. 

## Table of Contents

1. [Idle](https://github.com/theoallen/RMMZ/wiki/TBSE-Motion-List#1-idle)
2. [Damaged](https://github.com/theoallen/RMMZ/wiki/TBSE-Motion-List#2-damaged)
3. [Pinch](https://github.com/theoallen/RMMZ/wiki/TBSE-Motion-List#3-pinch)
4. [Evade](https://github.com/theoallen/RMMZ/wiki/TBSE-Motion-List#4-evade)
5. [Post Action](https://github.com/theoallen/RMMZ/wiki/TBSE-Motion-List#5-post-action)
6. [Dead](https://github.com/theoallen/RMMZ/wiki/TBSE-Motion-List#6-dead)
7. [Victory](https://github.com/theoallen/RMMZ/wiki/TBSE-Motion-List#7-victory) 
8. [Escape](https://github.com/theoallen/RMMZ/wiki/TBSE-Motion-List#8-escape)
9. [Skill Action](https://github.com/theoallen/RMMZ/wiki/TBSE-Motion-List#9-skill-action)
10. [Item Action](https://github.com/theoallen/RMMZ/wiki/TBSE-Motion-List#10-item-action)
11. [Intro](https://github.com/theoallen/RMMZ/wiki/TBSE-Motion-List#11-intro)
12. [Collapse](https://github.com/theoallen/RMMZ/wiki/TBSE-Motion-List#12-collapse)
13. [State-Based](https://github.com/theoallen/RMMZ/wiki/TBSE-Motion-List#13-state-based)
14. [Overriding Default Motion](https://github.com/theoallen/RMMZ/wiki/TBSE-Motion-List#overriding-motion)

## 1. Idle 

![sample idle anim2](https://i.imgur.com/JUads4Y.gif)

Default motion: ✓ (Mandatory)

This motion is played when the character is in the idle phase. However, the idle motion will be overridden by Dead motion when the character is dead. Pinch motion when the character is at low HP. Or state motion when the character is under influence of a certain state. At the start of the battle, the starting index of the idle motion will be randomized, thus you will not always start at the beginning of the animation sequence.

## 2. Damaged 

![Damaged](https://i.imgur.com/PaWDhTR.gif)

Default motion: ✓ (Mandatory)

This motion will be automatically played when the battler took damage. It returns to idle motion afterward.

## 3. Pinch 

Default motion: ✓ (Mandatory)

This motion will override the idle motion when the character is at low HP.

## 4. Evade 

![Evade](https://i.imgur.com/kgcIng2.gif)

Default motion: ✓ (Mandatory)

This motion will be automatically played when the character successfully evades an attack.

## 5. Post Action 

Default motion: ✓ (Mandatory)

This motion will be automatically played after the character does an action (skill action or item). This motion is recommended to use to make the character return to its home position.

## 6. Dead 

Default motion: ✓ (Mandatory)

This motion will override the idle motion when the character is dead.

## 7. Victory

Default motion: ✓ (Optional)

This motion will be played when the party members are victorious. Only valid for actors.

## 8. Escape

Default motion: ✓ (Optional)

This motion will be played when the party members are successfully escaped. Only valid for actors.

## 9. Skill Action

Default motion: ✓ (Mandatory)

This motion will be played when the character is using a skill. A default motion exists in the plugin configuration so that all of the skill uses the same motion, however, it is encouraged for you to customize each skill animation.

... A comprehensive explanation to customize the animation is under construction ...

## 10. Item Action

Default motion: ✓ (Mandatory)

This motion will be played when the character is using an item. A default motion exists in the plugin configuration so that all of the items use the same motion.

... A comprehensive explanation to customize the animation is under construction ...

## 11. Intro 

Default motion: X

This motion will be played at the beginning of the battle. This motion does not exist in the plugin configuration and you must configure it manually.

... A comprehensive explanation is under construction ...

## 12. Collapse

Default motion: X

This motion will be played when the character as a transition to the dead motion. This motion does not exist in the plugin parameter configuration and you must configure it manually.

... A comprehensive explanation is under construction ...

## 13. State-based

Default motion: X

This motion will override the idle motion and took the highest priority (after dead) when the character is under influence of a state and the state is tagged to have a custom idle motion.

# Overriding Motion

By default, all actors and enemies alike are using the same [default motion](https://github.com/theoallen/RMMZ/wiki/TBSE-Getting-Started#31-setting-up-default-motions). However, at some point, you may want to make a certain character has a unique idle sequence. Hence you need to override the default setting for some particular characters.

... A comprehensive explanation is under construction ...