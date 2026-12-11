Thanks for checking out my fangame, Sonic (Can Go) Only Up! -Jargonfox
This is v2.1.0




The game's SFGHQ page, check here for possible updates and the like:
https://sonicfangameshq.com/forums/showcase/sonic-only-up.3211/




About:
This whole game kinda just started up from me wanting to make a difficult Sonic thing in that Getting Over It / Jump King / Only Up / Get to Work sort of vibe, something where I can just have fun with level design, while knowing it will be difficult and frustrating.

The game includes seven acts, split by their themes, with each act including multiple zones within them. The acts and some of the zones are:

Act 1 - Genesis
Act 2 - CD-32 (various "side" games from the genesis era)
Act 3 - Advance
Act 4 - Rush trilogy (Including Colors DS)
Act 5 - Mania
Act 6 - ???
Act 7 - ???

Find out what Act 6 and 7 are by playing yourself!

If you get to the main menu, but realize your buttons aren't working, hit F1 to go back into the buttom mapping screen. You can also delete the "Data" folder inside the game folder to remove all your mapping data (and only your mapping data, your save file isn't affected).




EASY MODE:
New from the demo! In easy mode, you can place down a checkpoint by holding UP and pressing C (whatever you mapped for the C button). You'll have to stand on even ground to be able to do so, but once you have a checkpoint placed, you can hold down C to teleport back to it whenever. Use this to save yourself from falling down!

Also, easy mode prevents you from falling down between Acts, for example from Act 2 to Act 1, you will respawn back to safety when about to fall. If you do wish to fall regardless, you can either hold Down (whatever you mapped for d-pad down) while falling, or change the option from the settings screen to disable the respawning completely.

Keep in mind though that you can't get the true ending by playing in Easy Mode...




EXTRA MODES:
New in 2.0.0, extra modes give you options to spice up your gameplay! Have fun with these, when you play with saving on, you can use the usual Play menu to continue your run - going into a run through the extras menu always starts a new one, or takes you back to the bottom (if you have not yet beat the game once).

If you wish to unlock Extra mode without the need to complete the game first otherwise, if you know what you are doing, insert this code in the title screen, where you only see the game's logo:
    UP, RIGHT, DOWN, LEFT, START
Do note that a few of the settings will be locked in this case.




Alright so, more gameplay related stuff, hints and tips and such:

-You can only ever hold a single ring at a time, and rings are found at the start of each Zone. The rings found can be collected as many times as need be, though only when you're holding none. If a ring is transparent, it just means you're already holding one.

-If you paused the game using a controller, use [Enter] to unpause. Some funky technical limits with how this works and how the game handles pausing, sorry for the inconvenience.

-That "Display 'XX in timer" setting will display hundreds of a second with your ingame tamer, tho they aren't aaaactually hundreds of a second but frames at 60fps, so the 'XX will go from 0 to 59.

-Turning drowning music off will merely give you a few beeps when you're about to be running out of air, so yes you will still have an indicator of when things are going bad.

-As an overall tip for the game, try rolling and holding left/right to keep your speed up. Especially needed and useful when you want to get higher up along walls.

-The game autosaves every minute, but also whenever you return to the menu, pause, or close the game. Sonic's position can slightly screw up if a save and load happens during gimmicks (such as the rotating capsule thing, or clouds), so I recommend standing still when you do close the game. Please let me know if you find problems with the save/load system so I can add clauses to hopefully stop all of the possible problems.

-If you do get stuck, inside ground or whatever, press and hold down [F1] for a second to warp back to the start of the current act. Can only be done while standing still. You shooouldn't be getting stuck in general, but hey, figured an emergency thing doesn't hurt.

-The game has been built around Sonic's gameplay, however there is a way to unlock the other characters as well. These characters might have some balancing/level design problems, if you run into problems that stop you from advancing as them, please let me know and I'll fix things.

-The grind rails you encounter later on can be tricky, but as a rundown:
-You can only land on them once from a jump, if you jump again and try to land on one below you, you will fall through. Just avoid random jumping and you'll be fine.
-You will always attach onto rails when jumping onto ones directly above you, but you will go through then if you press and hold Up.
-You'll fall through all grind rails if you're falling fast enough.





-The game has a debug mode, like the demo did, but you'll have to actually play and progress to find out how to enable it!




Credits:

Game by Jargonfox

Sonic Worlds Delta by Damizean, MCKaosu, LarkSS, Techokami, Sparks, Mr. Potatobadger, Ice God 64, and Lange (as credits are listed in the .mfa file's "Author" text box)

Original sprites by SEGA, Sonic Team, and DIMPS.
Graphics used from rips by Paraemon, Techokami, TristRowdy, TerraEsperZ, Flare, Divine, and Random Talking Bush

Chaos Emerald sprites by Dolphman
Big the Cat sprites by E-122-Psi
Froggy sprites by earthbods
Infinite sprites made from Infinite's 3D model by Tyrzi
Infinite's glitch-like screen effects by Tyrzi

Imperial Tower (Sega Genesis Remix) by Dv2

Thanks to Tyrzi, Nano and Spark Vulpis for playtesting
Also thanks to everyone who played the demo and shared feedback either through comments, reviews, or videos/streams.

Sonic and the original games by Sega and Sonic Team




Update history:
2.1.0
-Added a "Visual FX quality" option to the settings screen, to reduce and remove some of the effects that cause slowdown for some players especially around the end of the game. If any specific screens or scenes still consistently lag, lemme know and I'll add more things for this option to affect.
-Added a new option for the "Display 'XX in timer" setting. The previous "ON" is changed to be worded as "FRAMES" and displays frames 0-59 (the game runs at 60fps, so this is the most accurate count for the time), but the new "100's" instead displays hundreths of a second (by multiplying the frames count by 1.666)
-Applied more spike collision fixes to when the player is running up a wall. This most prolly only affects a skip in Act 7, but hey.
-Fixed how player death and death count is handled, it went weird and overcounted in some cases.
-Released level map image files, check the Media tab on the game's SFGHQ showcase page for the link (it's the same link as for the assets)

2.0.1
-An aura scale problem with one character has been fixed
-Fixed an alt route in Plant Kingdom, stopped the spikes from killing the player while they are running along the wall
-"No drowning music" toggle now works as it should

2.0.0
(slightly reordered these update notes after 2.0.0)
Perhaps it's a bit too grand to call this update "2.0.0!!!" buuut this is the first time I add something a bit more proper and bigger to the game instead of just small additions or bug/level fixes.
	New features:
-The main menu has a whole new "Extra modes" menu, with alternate gameplay modes and settings. Many of these settings are based on player feedback and requests. These settings are:
---Roll jump lock, for disabling horizontal control after jumping from a roll, like some of the classic Sonic games did
---Knuckles climb fix, for if you want to nerf some cases of knux's climbing causing level zips
---No bumpers, for removing all of them from the game
---No water, for completely removing that, with the sections that used to have it now being weeeird and difficult
---Ring or shields, a setting for replacing the act rings with shield monitors (with Sonic able to use the elemental shield skills)
---Sub-goal type, currently has just two, being None (no sub-goals), and then Red Rings which requires you collecting every red ring in an act to be able to pass to the next one, with five per zone. Most of them you'll find em easily by taking the casual or long routes, but I'll also try to get level maps up some time soon so you can check for their locations.
-Also, if you ever want to just unlock the Extra menu from a fresh save (if you know what you're doing and just wanna go for it), input this code in the title screen, the screen where only the game's logo is displayed: UP, RIGHT, DOWN, LEFT, START
	Bug fixes and the like:
-Renamed one of the "Act X" ring warp titles in the results screen, was inconsistent with how it's written in the time trial menu
-Made it so that, when returning to the main menu from a time trial/challenge, the time trial screen selects the challenge you were just at, even after using the warp rings to move on to another challenge (previously didn't account for warp rings changing the menu return value)
-When in any mode with no saving, the game won't save top reach times and such records any longer. Will still save any Bigs you find though.
-Speaking of records, new top reach records should now get saved properly. I might make it so that the game saves character and form specific records seperately, but that'll be for a future update.
-Activating debug mode no longer makes you permanently invincible
-Disabled debug mode from being possible to activate in the challenge mode results screen
-Sonic's Super Peel-out is a bit stronger now, a slight bit stronger than spindash at full charge (previously had the same max speed and didn't really have a point)
-Knuckles can now properly glide using any button, unlike in stock Sonic Worlds (the framework I used)
-Big and Shadow will no longer softlock when using their stomps between acts
-Super Flickies hitting a specific thing no longer affects Tails's movement, doesn't make a weird no-contact ghost bounce happen now
-Failing in the final event in Normal or Hardcore mode now counts as a death for the final counter
-Fixed a few bird problems (not related to Tails's birds)
	Level design tweaks:
-A bit of solid ground added on the uppermost section of Emerald Hill, between that and Launch Base. Hoping it might catch some falls, and it even allows for a skip if you find it.
-Fixed a super form related problem with the pods yeeeeting to the sky after they ahve moved first, a problem I kinda hadn't expected when adding the super form speed boost to them
-Added a silly shortcut possibility from Launch Base to Mushroom Hill
-Slightly changed some collision stuff for the brown mushroom trunk(?) parts around the start of Mushroom Hill. Also, fixed a ramp-looking part at the higher section of the zone that actually wasn't a ramp (not it doesn't even look like a ramp, wasn't supposed to be a ramp at any point)
-Removed a randomly floating level decor in Tidal Tempest
-That one room in Chaos Angel with the really tough piano-wall jumps is a bit easier now. The zone in general has some minor adjustments here and there.
-Slight layout additions in Aquarium Park, so that the sections are possible even if there's no water
-A small platform extension added to the very start of Act 5's zone 2, to hopefully prevent the instant fall back to zone 1
-The transition bit between Act 5's zone 3 and zone 4 now has a little platform in there with a spring, to hopefully give a backup route for getting up if you're struggling to keep up the speed
-Act 5 zone 4 got a few changes: Replaced some blue/special spikes with normal ones, did some slight layout changes and additions, and added more ceiling spikes in general. Basically, I felt like, based on seeing players getting through, that this zone was too easy. Just a bit of pain was needed here.
-Added balloons to the lower side of the game's last water section, to make it possible to clear even if there's no water
-Bubble spawners in some acts now properly get destroyed when if for any reason there is no water

1.3.1
-Fixed "Back to bottom" working a touch silly in some postgame cases and not resetting all the progress-related values.
-Moved one of the nuts in Egg Rocket downwards by a little bit, to prevent accidental crush-deaths when approaching it at full speed
-Hooopefully fixed some ending cutscene related graphical shenanigans

1.3.0
	New gameplay features:
-Added a character selection to the time trials/challenges, you'll need to beat the game on atleast normal difficulty to be able to change the character though (the same as with the main gameplay mode). The records are saved independently for each character. The final challenge is still exclusive to Sonic.
-If you hold Up as you're about to latch onto a grind rail from below, you'll instead go through it.
	Bug fixes and level layout stuff:
-"Game cleared with" text in the statistics - goals screen shouldn't be visible until applicable now
-The second to last goal no longer gets filled by only partially filling the requirements, and isn't possible to get via debug mode any longer
-An unlockable character should no longer be invisible in the challenge mode's results screen
-Filled some mooore gaps so that the player wouldn't get stuck in some silly cases
-Tidal Tempest now has a wider recovery point further underneath the first vertical water pipe.
-Fixed some special/blue spikes in the fourth zone of Act 6, they were behaving silly
-Changed some level layout stuff in Act 7, mainly for sections I ended up not being happy with, or ones I felt are too easy. Also added a few alternate paths, and some new shortcut possibilities.
-Also with Act 7, changed some special spikes to normal spikes.
-Fixed a debug mode related super form thing that can softlock the game at the very top
-Hid a couple of silly easter eggs. They don't affect or unlock anything, though.

1.2.3
-Main menu displays : correctly when you have hours in the timer
-Added another boost ring by the bumpers towards the end of Aquarium Park, to make it possible to get to the shortcut by bouncing on the bumpers
-Added another tree to the upper section in the third zone of Act 5, for a simpler and more consistent skip. Also changed one spring-filled platform to be the go-through type, for possible slope jump shenanigans from under it.
-Fixed music changing to a wrong one if you go back and forth between Act 6 and Act 7 during a final thing
-Act 7 has a skip around the start now, around when the bouncy section stops.
-Finetunes to some animations during a final thing

1.2.2
-Super forms won't have their movement stats go weird when entering and then exiting water now. Some also got a jump height boost underwater cos of some changes I did.

1.2.1
-Blocked some more gaps I had missed
-Fixed an intangible platform in Route 99
-One of the characters no longer gets stuck in screen transitions when using his movement tech
-Added some better recovery points for Act 5
-Act 5's first zone's clapper things could be unreliable and inconsistent at some specific speeds, shooould be fixed now
-Third zone of Act 5 now has a small little skip around the start
-Fixed Act 6's percentage display, I think I had broken it when I fixed another previous problem, oops
-Small overall fixes in Acts 5-7

1.2.0
A bunch of updates to fix things with the unlockable characters, and some post-game fixes too.
-Fixed both the statistics screen being buggy and Big info not loading correctly if you had no ongoing run, for example after clearing the game but not yet starting a new run. Also fixed some other text problems in the goals screen, the second to last goal now gives a bit more of a direction/hint on what to do (and as an additional hint, get that S-monitor, it's by the ring).
-Found out about Knuckles' silly climbing glitch. Implemented a fix, but disabled the fix cos playing with the glitch is fun hah.
-Fixed a big level design oopsie when playing as Knuckles in the final act in Hardcore mode. You can actually clear the game now.
-Fixed Tails' Tails being weird during some falling cases.
-Filled a bunch of gaps with actual collision. They still appear and look like you could go inside them, buuut hopefully this prevents getting stuck inside them in some silly cases.
-Fixed a problem Tails can have when entering the final water pipe in Tidal Tempest.
-Small adjustments in Isolated Island for safety
-Took out a lil bridge bit in Route 99 that I had added in 1.1.0. Added a sloped ceiling thing to one part to allow a silly looking skip (I'll leave it silly on purpose, does the silliness cos of the ramp mechanic lmao).
-Agaaaain tried to fix that high pitch SFX problem after the pipe in Egg Rocket, this weird problem is the bane of my existance right now lmao
-Repositioned one safety platform in Chaos Angel to hooopefully make recovery a taaad bit easier. Also made a route somewhere specific a bit easier to find and get to.
-Plant Kingdom now has a couple of extra mushrooms towards the end, and a better recovery point/chance for one vertical drop.
-Some small adjustments in Asteroid Coaster, to hopefully not punish one specific slope jump that badly.
-Added a safety platform right to the start of Act 5, hopefully to prevent instant Act 5 to Act 4 falls a lil bit.
-The first zone of Act 5 has one part adjusted so that it's not so crazy difficult with Knuckles
-Made a few skips between Act 5's first and the second zone a bit more doable, my previous skip plans didn't work quuuuite as well as I had originally thought.
-Hid one bit in the third zone of Act 5 behind fading graphics, to make it feel funkier.
-Added an alternate path towards the end of Act 5's last zone, and also added a gate that locks you into the previous path. A few spikes added as well, not into any super hazardous spots, but still.
-General adjustments here and there to various parts of Act 5
-Made Big actually show up on the screen during Act 6 when taking the casual route, so that you don't have to look for him completely blindly. It's tricky enough getting to him even if you know where he is.

1.1.1
-A new easy mode option added to the settings screen, named "Easy mode act fall type". "Respawn" is the new default setting, where you will instead teleport back to your last checkpoint when about to fall between acts (for example from Act 2 to Act 1, that being from CD to Genesis). You'll teleport to the start of the act if you didn't set up a checkpoint. If you want to still fall between the acts in this mode, you can hold Down (whatever you mapped for down arrow) when falling, and if you want the old mode back where you always fall you can just change the setting. I'm hoping this "Respawn" setting makes it a bit less frustrating with the act falls and checkpoint resets.
-Fixed main menu being muted after revisiting button config
-You can no longer do the easy mode checkpoint teleport during screen transitions
-Act 2 camera problems relating to easy mode checkpoints mooostly fixed, there's only a sliiight bit of jank in Toxic Caves but eeeh it's fine enough

1.1.0
This update in general is a collection of a bunch of small adjustments for a better experience through the levels.
-Fixed the percentage that's displayed in the statistics screen just being 0 if you have percentage display set to OFF, the game now properly keeps track of the % even if you don't have it visible during gameplay. If it still shows 0.0%, jump into the gameplay and then check the statistics again.
-The statistics - goals screen now displays characters you've beaten the game with (doesn't count for difficulty modes or endings, anything counts)
-Super forms can now push the launch base pod capsule thing forward when inside (by holding right), so they shouldn't run out of power/speed any longer due to the rolling momentum being slightly different
-Changed how the water sliding sound in Isolated Island works on technical level (for the players it's still the same), to hopefully prevent other sound effects getting muted
-Hopefully also fixed the weird high pitch sound problem with Egg Rocket's pipe(s), it's just a weird problem that I don't fully get why it happens
	Level design tweaks:
-Slight visual changes and extra arrows in a bunch of random zones, but those don't affect gameplay
-Made a big skip late into Emerald Hill easier to take by adding a spring into a palmtree, required a janky slope jump earlier
-Added a couple more bumpers in Casino Night, made a platform after upward red springs wider/complete, and also changed one of the arrows at the start to hopefully not make it so vague where to go
-Added a little platform by a capsule pod thing in Mushroom Hill, to hopefully encourage taking the platforms a bit more. Also made a little change to one recovery point with a slope so that it's easier to spindash up and out from it.
-A few clouds added in Sky Sanctuary to make some parts a bit less tedious, and also moved some of the swinging spiky balls to be not quite as hazardous (the placements were a bit too evil previously)
-Buuut on the other hand, moved some of the spikyballs down in Wing Fortress, to make them more dangerous. Also repositioned a moving platform towards the end of the zone a bit higher up since it wasn't possible to reach another one above previously, oops
-A bunch of small changes in Toxic Caves' sections right after the pachinko part to make it less frustrating and a bit clearer on how to get through
-Fixed a spring in Tidal Tempest that didn't have collision previously
-Moved some spikes in Marina Madness higher up, adding a bit of extra danger to the zone. Also added a couple of extra balloons, and a shortcut to Isolated Island
-Added a few extra platforms in Isolated Island, both for safety and for skips. Also fixed one platform that didn't have collision
-"Completed" a bridge in Ice Mountain, didn't feel necessarily to have a gap in it
-A couple of safety platforms added to Music Plant, also changed one section with bumpers to include a cloud instead
-Repositioned some small things in Route 99, added some safety and alt-route platforms too
-A few small little safety platforms in Chaos Angel as well, and also changed some parts where falling down took you straight onto some spikes, was a bit too unfair
-Added some extra mushrooms at the start of Plant Kingdom, and changed one towards the end to a stronger variant
-Added some more platforms in Aquarium Park. Also added some extra rails and adjusted existing ones to encourage taking a non-bumper route, aaand also hid a new vertical teleporter for a lil shortcut
-Some very small adjustments in Acts 5-7 which I'm not gonna list and spoil here. Another update might have more changes here, I still need to get more feedback on things and see how players make it through these areas.

1.0.2
-Act 3 had the default spawn point in a wrong place, far too high up. While this only affects an optional time trial challenge, it's still baaad, so I got it fixed

1.0.1
-Fixed a problem with dieing in Act 2 with the camera not staying still and Sonic needing to fall aaaall the way to the bottom of the act before the death registered

1.0.0
-The initial release!
-Compared to demo the full release has: main menu, easy mode, cutscenes, more stages, endings, credits