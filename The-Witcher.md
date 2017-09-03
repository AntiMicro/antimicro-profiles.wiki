Completely redone profile for "The Witcher" (including "Enhanced Edition" and "The Rise of the White Wolf" mod), the old one was missing several (for me) essential keybindings.

---

# General notes

* key-binds used were the default US key-binds 
  * **Note:** I used [this table](http://witcher.wikia.com/wiki/The_Witcher_controls), which should work for everyone, but I may have missed a key or two (I use a German keyboard)
* action names for every binding for easy lookup on a second screen or mobile (via screenshot)
  * exceptions are the trigger buttons and analogue sticks, since their actions currently do not allow to be named (see AntiMicro/antimicro#41)
* Profile tested with an Xbox One Controller (Original, not the S) through ~~Chapter I and most of Chapter II~~ the whole game, adjusting it as necessary
  * it has been tested with OTS mode only, since I find the isometric mode to be just awful to play with
* ~~Mouse-speed setting in AntiMicro does not seem to affect camera rotation in the game, however it does affect cursor movement in menus~~
  * ~~use the Camera Sensitivity Setting in the Game options instead~~

# Key-binds

## Set 1 (default)
![image](https://cloud.githubusercontent.com/assets/556162/25307868/69f66f4e-27a9-11e7-8c2a-fde4049dad9c.png)

* everything you need for interaction and most fighting
* _DPad:_ also serves as a selector for dialogue options 1-4 (which is enough for most dialogues)
* _A_, _Right Shoulder Button_, _Left Stick Click_, and _Right Stick Click:_ also usable as dialogue options 5-8 (though I haven't encountered anything more then 5 yet).
* _Left Trigger:_ `Right Mouse Button` (Sign Casting) & _Right Trigger:_ `Left Mouse Button` (Sword Attack)
  * it seems confusing, but most other games these days use the _Right Trigger_ for primary and _Left Trigger_ for secondary shooting/attacking, so it turns out this plays more intuitive
* _Guide Button:_ it may or may not activate steam overlay alongside pausing the game, but this is an issue with AntiMicro, or rather the SDL Library and/or Windows' drivers (also see AntiMicro/antimicro#90)
  * if this is an issue for you, remove the binding and/or rebind it to _Left Shoulder Button_ + _Y_, more on that below
  * personally, I had to disable Steam's overlay anyway since it was crashing my game

## Set 2 (while holding _Left Shoulder Button_)
![image](https://cloud.githubusercontent.com/assets/556162/25307877/72c2700a-27a9-11e7-8891-9efe05ba7199.png)
* everything non-essential and/or non-time-critical
* combat styles can be changed while a swing is performed
  * alternatively you can press the respective weapon button to switch styles
* _A_ and _B:_ those were extremely valuable to me since auto-saving in this game is cumbersome at best, sometimes it won't auto-save for hours
* _Y:_ "Extra Weapon 1" - this is your additional heavy weapon, which you probably won't end up using anyway (they don't scale with damage bonuses from witcher fighting styles, there is just no point in using them), so here are a few alternatives:
  * `Spacebar`: Pause the game (this is bound to Guide in the default page)
  * `Alt`: Showing and Hiding visible object names for more immersion, freeing up _Right Stick Click_ in the process
  * `G`: swap camera sides in OTS Mode. I personally haven't needed this yet, but I can see how it could be useful
* _X:_ "Extra Weapon 3" (weird choice of counting since "Extra Weapon 2" is only received towards the end) - This is the small weapon slot for torches, daggers and small axes. You probably won't use them either, but at least the torch has its uses every now and then.
* _Guide:_ in a perfect world this would be the one triggering Steam Overlay while in default mode only pause is activated, but we all know the world is cruel
* _Right analog stick:_ Mouse movement is slowed down in this mode. I found it useful in certain menus when you just need a tiny bit more precision. Does not affect camera rotation (see General note above)
* _Right Shoulder Button:_ Cycles through various camera modes as follows:
  1. "Switch OTS Camera Side"
  2. "Flip OTS Camera"
  3. "High Isometric Camera"
  4. "Low Isometric Camera"
  5. "OTS Camera"
* _Left Trigger_ and _Right Trigger_ speaking of camera, this changes zoom level in OTS mode, rarely used in my experience
* _Left Stick Click:_ `Esc` for normal button press,  `Alt` + `F4` after 0.5sec to Quit (the game asks for confirmation).

# License and crediting
I was never a big fan of the GPL, but I don't mind. This is my personal profile anyway, if anyone can have fun with it too so be it :) credit could either be mihawk90 per my account name, or Tarulia per my usual online alter ego (preferred)