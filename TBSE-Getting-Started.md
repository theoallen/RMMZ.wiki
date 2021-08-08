This page will tell you how to get started to use TBSE for your RPG Maker MZ project. 

**DISCLAIMER: THE PLUGIN IS NOT YET FINISHED. IMAGES SHOWN BELOW ARE SUBJECT TO CHANGE**

## 1. Installation

Drop [this plugin](https://github.com/theoallen/RMMZ/blob/master/Sandbox/TBSE_MZ.js) in your project at the "js/plugins" directory. Enable it through the plugin manager.

However, the homework is not done yet. Due to how the action sequence is processed in this plugin, you have to manually set them up yourselves. Otherwise, it will not work.

## 2. Spriteset Rules
### 2.1 Spriteset Format
TBSE allows you to use your very own format of a sprite sheet. Whether you want to use the default RPG Maker SV sheet or be liberal about it. That said, you have to set the rules within the plugin parameter. Let's take a look.

![Sprite Size](https://i.imgur.com/F2yCesT.jpg)

The default TBSE sprite format uses the default MZ side view sprites, which are 6 rows and 9 columns.

![Sprite size](https://i.imgur.com/5E6cTYO.jpg)

However, you're free to change this format as you see fit. For example, you want to use a 6x4 format (6 rows, 4 columns). Change the plugin parameter accordingly. We are going to use [this sprite format](https://i.imgur.com/O5zwKkU.png) as an example.

![Sample](https://i.imgur.com/iddaIah.jpg)

### 2.2 Naming Rules

Using our previous sprite sample, let's name the sprite name "Gunslinger.png" and put them in at "img/sv_actors" folder. To use the sprite as the battler graphic, go ahead to the actor database and change the SV battler graphic to our "Gunslinger" graphic. The graphic might look like it is being cut, but it will not be a problem.

![Set SV Graphic](https://i.imgur.com/hfG4aJE.jpg)

However, 6x4 sprite size is very limited in terms of available animation frames. You can extend the available frames using another sprite sheet by adding a suffix on their name. Let's say, we are going to add this ["Gunslinger_2.png"](https://i.imgur.com/5SYJ4v7.png) in our collection. The way to use the second sprite set will be explained later. If you don't like the "_2" suffix, you may also change the suffix as you like. However, the sprite set format must follow the universal rules you have set in the plugin parameters.

## 3. Motions

### 3.1 Setting up default motions
TBSE uses the versatility of the plugin commands introduced in RPG Maker MZ. And thus, we are going to use common events to do our animation. First of all, we have to determine each of these motions belongs to which slot in our common events.

![Default Motion](https://i.imgur.com/AShYBEe.jpg)

The number represents the common event ID you're going to use as the idle sequence. The animation will be universally used by all actor battlers (and enemies that you have tagged it as animated). If you do not wish to use the default ID, you may change it here. In this example, we are going to use a common event ID to set our animation up.

### 3.2 Creating motion

In TBSE, you are free to pick any frame within your sprite set at any time without restriction. However, the consequence is that you have to manually configure how your animation behaves. In this example, we are going to make an idle animation. In TBSE, each frame in a sprite has an index value. We are going to use this index value to manually create a motion. See the following image sample.

