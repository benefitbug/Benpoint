# Benpoint
Benpoint is a ZMK based, wireless, split, ergonomic, ultra-low profile keyboard featuring in-built tenting and a Trackpoint.

## Warning
**YOU PROBABLY DON'T WANT TO BUILD THIS KEYBOARD.**
There are several problems that have yet to be ironed out, and the design is not very community-friendly.
Some components are not readily available off the shelf and are very expensive, with the full BOM coming in at ~$150 without shipping. This is assuming you have a good 3D printer at home. Also, this board is a pain in the a$$ to solder, to a point where I guarantee you will f**k up your first couple attempts at it. This is especially unfortunate because none of the components are socketed, meaning they are basically impossible to reuse.
These shortcomings are mostly to save thickness here and there, but also in part due to myself not being an engineer or a product designer of any sort. I'm just an amateur hobbyist who wanted to build something cool.
So... all I'm trying to say is, think very long and hard before actually attempting to build a Benpoint. There will NOT be a thorough build guide.
### Then why share the project in the first place?
Well, mainly because I want to inspire people to make better designs. I would like to see a nicer iteration of Benpoint be designed by smarter people and maybe even get sold as a complete kit, so that more people could enjoy the cool features of this keyboard.
Speaking of which...

## Features
### 1. Tenting
Personally, I cannot live without some level of tenting, which necessitated an in-built mechanism. I've had very good experiences with laptop kickstands, so I decided to build Benpoint around them. They inevitably add some bulk to the board, but this was the one thing I wasn't willing to compromise on.
### 2. Portability
#### 2-1. Switch and form factor
I wanted a keyboard that doesn't require a separate bag to carry around. Using the PG1316S ultra-low profile switches, this board comes in at 18mm at the highest point, and 6mm at the lowest. The two halves magnetically stack on top of each other to achieve a combined height of 25mm, which I feel is moderately pocketable. Also, due to the 17x17mm key pitch and 3x5 layout, I was able to cram 22 switches per side into a 116x86mm rectagular case.
#### 2-2. Wristrest
Tented keyboards generally require the use of wristrests. However, carrying around a separate wristrest, or designing a case with one, isn't very portable. That is why Benpoint exposes the outer edge of the PCB, so that when tented, the keyboard (and by proxy your wrists) is as close to the desktop as possible. This allows your palms and wrists to rest on the desktop surface without any serious ulnar extension.
#### 2-3. Trackpoint
A keyboard's portability is rendered somewhat moot if you need to carry a separate mouse. While there are several popular in-built pointing options for keyboards, namely trackballs and trackpads, most of those options add too much height to an ULP board. That's where the star of the show, the pointing stick (generally referred to as 'Trackpoint'), comes in. The Sprintek SK8707 module, while somewhat expensive at $25 a pop, is very high quality and fits flawlessly into the thinner profile of Benpoint.
### 3. Configurability
There are two possible positions for the trackpoint. The 'main' configuration has the TP beneath where ,(comma) key would be on a qwerty layout, and is designed to be used with the middle finger. The index design has the TP where the screen would normally be, and is designed to be used with... well, the index finger. I think most people would find the index config much more appealing, and that was actually the first design I made. However, when using it tented, I realized that by pushing the TP leftward the entire board wants to tip over. This got on my nerves quite a bit, which is why I decided to move the trackpoint in the main configuration. I do believe the most ideal position for a TP is in the middle of yuhj, but this was impossible due to the shape of PG1316s.
Also, while Benpoint features a trackpoint and up to two nice!view screens, they are by far the most expensive parts and aren't reusable. Thus, if you would like to skip them, you can. In fact, I recommend you skip them at first, and see if you like the switch-feel and layout before you commit to using expensive parts. I do believe a screen on the peripheral side (left one) is basically unnecessary, since it doesn't serve any function other than showing battery percentage.
### 4. Battery Life
Not gonna lie, battery life on the central(right one) side is kind of horrible. I have seen the battery drain up to 40 percent in a single day of use, meaning it has to be charged every couple days at the very least. The main culprit for this abysmal battery life is the TP module, so without it the battery becomes a non-issue.
On the other hand(pun intended), the peripheral(left) side has weeks, if not months, of battery life. This is why I feel a screen is unnecessary.
### 5. ZMK + ZMK Studio Support
The firmware is built on up-to-date ZMK, and supports ZMK studio. If for some reason the firmware breaks in the future due to ZMK updates, the latest confirmed to work release of ZMK is 0.3.0.
Also, on-the-go keymap change with [Studio](https://zmk.studio/) support.

## Firmware
Flash the appropriate firmware from the [Releases page](https://github.com/benefitbug/).
Most people will be fine with just flashing the firmware and using ZMK Studio to change keymaps. However, if you want to change more settings (such as adding combos and changing TP sensitivity), you can do one of the following.
1. If you have a personal zmk-config that you are using, add [Benpoint ZMK Module](https://github.com/benefitbug/zmk-module-benpoint/) to your personal zmk-config/build.yaml. When doing so, on top of the regular .conf and .keymap files, you also need to copy over mouse_tp.dtsi file to your config folder, as it contains TP related behaviors and settings.
2. If you don't know what that means, just fork [Benpoint ZMK Config](https://github.com/benefitbug/zmk-config-benpoint/) and tinker with files in the /config folder.

## Possible Future Improvements
### 1. 3D Printed Tenting
As nice as laptop kickstands are, I should probably design a 3d-printable tenting mechanism to replace it. However, I am not in a hurry to do it. Please feel free to design your own case. 3D models for the case and the PCB are [here]().
### 2. MCU solderability
Having to surface-mount nice!nano board is a very difficult soldering challenge, but a necessary one, due to 3 reasons. First, thickness. Second, trackpoint driver for ZMK, courtesy of infused-kim, is developed for and only for nice!nano. Finally, there is no castellated version of nice!nano on the market. If in the future any of these problems get solved, I will redesign the PCB.
### 3. Better Switches
PG1316s switches, as cool as they are, aren't very good in regards to modern keyboard standards. They are expensive, loud, pingy and show some reliability issues after prolonged use. If a better ULP option comes along, I will update the PCB to fit them. Currently, Kailh PG1316C and Framework One-key module seem like promising options, but they are not available just yet. 

## Build Guide
... Okay, I know I said there won't be a build guide, but there are a couple things you need to know.
Everything else about this build is quite standard for a ULP board. However, surface-mounting an MCU that was meant to be through-hole soldered is a truly hellish task.
I do believe this can be done with a hot-plate, but I haven't tried it. Instead, I solder it with an iron, using a super sharp tip.

BTW, the GND pin is almost impossible to do it this way, because its thermal mass is so much larger than other pins. So um... Good luck.