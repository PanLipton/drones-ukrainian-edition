**English** · [Українська](README.uk.md) · [中文](README.zh.md)

# Drones Ukrainian Edition: full guide

A Project Zomboid Build 42 mod: a radio, FPV goggles and drones you really fly. The camera goes with the drone, your body stays behind.

**[Get it in the Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3861357180)**

![banner](https://images.steamusercontent.com/ugc/9535929528785984613/07C08C4D971EA4AA4281C2CA8380C8D964CF3095/)

**Contents:** [Getting started](#getting-started) · [Where to look](#where-to-look) · [Magazines](#magazines) · [The drones](#the-drones) · [Fitting parts](#fitting-parts) · [Crafting](#crafting) · [Controller and frequencies](#controller-and-frequencies) · [Flying](#flying) · [Control](#control) · [Battery](#battery) · [Range and signal](#range-and-signal) · [Bombs and drops](#bombs-and-drops) · [Explosions](#explosions) · [Losing control and crashes](#losing-control-and-crashes) · [Noise](#noise) · [Weather](#weather) · [Being shot down](#being-shot-down) · [Repair](#repair) · [Night vision and thermal](#night-vision-and-thermal) · [Piloting skill](#piloting-skill) · [Multiplayer](#multiplayer) · [Drone pilots of Project A-Life](#drone-pilots-of-project-a-life) · [Sandbox options](#sandbox-options) · [Compatibility](#compatibility)

## Getting started

1. Subscribe to the mod and to [ZombieBuddy](https://steamcommunity.com/sharedfiles/filedetails/?id=3619862853). On the first start ZombieBuddy asks you to allow this mod: without that the camera cannot leave your character.
2. Find a TX12 radio controller, FPV goggles, a drone and a battery. See [where to look](#where-to-look).
3. Keep the goggles and the controller in your main inventory, not in a bag.
4. Right-click the drone, **Inspect**, install a battery. One is enough.
5. Set the drone on the ground, right-click it, **Launch**. The goggles and the controller go on by themselves.
6. Press **?** in flight for the help screen.

Passengers can launch a drone from a car or camper, out of their window. Drivers and players underground cannot launch.

## Where to look

| Place | Chance |
|---|---|
| Army lockers and army storage | the best |
| Electronics stores | low |
| Police car trunks and glove boxes | rare |
| Wardrobes | very rare |

The drop system and both cameras can turn up as ready-made items too. The bigger the drone, the rarer it is.

## Magazines

![magazines](img/magazines_en.jpg)

Two magazines teach what you can build for a drone. Read one once and the recipes are yours.

| Magazine | Teaches |
|---|---|
| **Ukrainian Experience** | Night vision camera, thermal camera, converting a Scout to FPV drone 7″ |
| **Ukrainian Experience • Advanced Edition** | Drone drop system |

Both are found in army surplus literature, on electronics store magazine shelves and, rarely, on magazine racks. The second one is rarer. What each recipe needs is in [Crafting](#crafting).

## The drones

| Drone | Weight | Top speed, tiles/s | Carries |
|---|---|---|---|
| Scout drone | 0.8 | 4 | nothing |
| FPV drone 7″ | 1 | 7 | 1.6 |
| FPV drone 15″ | 1.9 | 5 | 4.5 |

The Scout carries nothing but flies the furthest and can hang in the air without a pilot. The two FPV drones carry devices and fall when you let go.

A drone climbs up to 30 m.

## Fitting parts

Right-click a drone, **Inspect**. The window shows its condition, range, flight time, load and every place a part can go. Your character does the work by hand, and everything installed is visible on the model.

| Part | Time | Notes |
|---|---|---|
| Battery | 2.5 s | Ordinary game batteries. Two bays, the charge of each is kept |
| Drop system | 3.5 s | FPV drones only |
| Camera for the dark | 2 s | One per drone |
| Bomb, grenade and so on | 1 s | Up to 3 with the drop system, 1 without it |

Times are for a beginner. Taking a part off takes as long.

## Crafting

| Result | You need | Learned from |
|---|---|---|
| Night Vision Camera | Camera or High-end Camera, Scrap Electronics, Duct Tape, a surface | Ukrainian Experience |
| Thermal Camera | Camera or High-end Camera, Scrap Electronics, Duct Tape, a surface | Ukrainian Experience |
| Scout converted to FPV drone 7″ | the Scout, Scrap Electronics, Duct Tape | Ukrainian Experience |
| Drone drop system | Scrap Electronics, Wire, a surface | Ukrainian Experience • Advanced Edition |
| A repaired drone ([Repair](#repair)) | the damaged drone, Scrap Electronics, a screwdriver | known from the start |

A converted Scout keeps its batteries, frequency and damage.

## Controller and frequencies

- Every drone has its own frequency, 5645 to 5945 MHz. You can change it in the drone window.
- The TX12 radio controller hangs on a belt. Take it in your hand, aim and click to open it.
- Taking the controller and putting the goggles on takes time, like any item. **Open the controller** in the inventory first puts away what your hands hold, then takes the controller and opens the window. **Launch** and **Connect** send the drone up once the goggles are on and the controller is in hand.
- Dial a frequency and press **Connect** to fly the drone that answers on it, or **Watch only** to see its camera.
- **Pair** a drone and the controller remembers it. It keeps 8 drones.
- The controller shows the charge of the dialled drone and roughly how far it is.
- A drone lying far away, even beyond the loaded world, can be woken and launched from the controller if the signal reaches it.

## Flying

![fit](https://images.steamusercontent.com/ugc/15285829642596326490/8591C04FACE71822270A08500B092FC7BF533849/)

| Key | What it does |
|---|---|
| **W** | Fly forward |
| **S** | Fly back |
| **A** | Fly left |
| **D** | Fly right |
| **←** | Lean left |
| **→** | Lean right |
| **↑** | Climb |
| **↓** | Descend |
| **Space** | Drop a device |
| **End** | Land |
| **Right mouse button** | Show the trajectory (hold) |
| **Home** | Camera: drone or lens |
| **N** | Camera for the dark: on / off |
| **?** | Help |
| **Page Up** | Casual / realistic control |
| **Mouse wheel click** | Emergency: drop the control |

- **Esc** in flight opens the game's pause menu: in single player the time stops, and Options are there to change keys without landing. The game's pause key (**F2** by default) stops the time too. In multiplayer the menu does not stop anything, and the drone waits while it is open. The game's speed buttons stay in the top right corner, without its clock, and work with the mouse; fast forward speeds up the world, not the drone.
- There are two controls, casual and realistic, for the keys, a gamepad and a real radio. See [Control](#control). The table above is for the casual one.
- The **mouse wheel** climbs and descends too, about half a metre a notch: away from you is up (with the realistic control in Project Viewpoint it tilts the camera). It can be switched off in Options → Mods, where a wheel click made while turning can also be ignored (off by default).
- **Home** switches between the view of the drone and the view from its lens.
- From piloting level 2 a drone takes off from your raised hand. Before that, set it on the ground.
- **End** lands. It will not land on a sloped roof.
- While you fly, your character stands still and cannot react. Have somebody watch your back.

### Indoors

A drone flies through doorways, open doors and open or broken windows. Walls, fences, closed doors and ceilings stop it. Cars and campers are solid up to the roof: climb above it to cross.

Furniture is solid too. The drone flies over a table, a bed or a counter and not through a fridge or a wardrobe. It passes under a table, and it can land on a sofa or a table: it waits there, and you can pick it up or launch it again. With [Project Viewpoint](#compatibility) it takes the shape of the 3D models, so shelves and the space between chair legs are what they look like.

It works in the vanilla view and with [Project Viewpoint](#compatibility) alike. The vanilla view shows the rooms from above, as the game does, Viewpoint shows them from inside in 3D.

![floors](https://images.steamusercontent.com/ugc/11828740834274028126/2314F8238893649519867A4966B9EA5AF02FA0AB/)

![window](https://images.steamusercontent.com/ugc/12259975234402535941/95E0ADBC53C0CDC47C7E3BEAB22D162CEAAC2971/)

![window_drop](https://images.steamusercontent.com/ugc/9423490682127363161/0CD3E261A49C93BCB0B17760FCA111DB8A07A1D6/)

![window_home](https://images.steamusercontent.com/ugc/15183106945429223042/113D9767D39C8A16041CD20CC9EEE161D1C8906C/)

### Out of a car window

A passenger launches from their own seat, with the car standing or driving.

- The window rolls down by itself and the drone goes out of it. It takes a couple of seconds.
- It needs piloting level 2, like any launch from the hand.
- The drone leaves at the speed of the car and keeps it for a moment. Move a stick or press a key and it is yours, otherwise it brakes and hovers. A fast car outruns it.
- The driver cannot fly.

## Control

Choose the control in the right-click menu of the controller item, **Drone control...**, or in Options → Mods. **Page Up** changes it in flight. On your very first flight, and on the first one with a new gamepad or radio, a window on the left shows what every stick and key does. At the bottom of the picture there are only the key of the help, **?**, and the control you fly with; the help opens in a window of its own.

| | Casual (default) | Realistic |
|---|---|---|
| How it flies | Goes where you push and stops by itself | As in FPV simulators: you tilt the drone. The harder the tilt, the faster it goes |
| Letting go | It stops | Gamepad and radio: it stays at that angle and flies on, flips too. Mouse: back in the middle of the circle it levels out and glides on. Tilt it back to brake |
| Top speed | as in [the table](#the-drones) | up to 2.6 times faster |
| Height | Kept for you | Gamepad and radio: the throttle is the thrust itself. Mouse and keys: kept as far as the motors can, a hard tilt loses it |
| A fast hit into the ground, a wall or a vehicle | It stops | A crash |
| For whom | Everyone | Those who fly real drones or want to learn |

### Keyboard and mouse

| | Casual | Realistic |
|---|---|---|
| **W** **S** | Up and down the screen | Higher and lower |
| **A** **D** | Left and right on the screen | Turn the nose |
| Mouse | - | Tilts the drone: the further the cursor from the middle, the harder. Up is where the nose points |
| **↑** **↓** | Higher and lower | Tilt forward and back without the mouse |
| **←** **→** | Bend the course | Tilt left and right without the mouse |

With the realistic control move the cursor to the middle of the circle first: until then the mouse does nothing, so the drone does not dart off.

### Gamepad

An Xbox, PlayStation 5 or PlayStation 4 gamepad works right away, in both controls. The mod draws your model and calls the buttons as they are written on it.

| Gamepad | What it does |
|---|---|
| Left stick | Height and turn |
| Right stick | Flight |
| RT / LT | Drop one device / show the trajectory (hold) |
| A / B | Land / drop the control |
| X / Y | Camera for the dark / change the view |
| Back | Help |
| D-pad up and down | Tilt the camera in Project Viewpoint |
| D-pad right | 3D of Project Viewpoint and back |

The table has the Xbox names. With Steam Input on, every gamepad reaches the game as an Xbox one: choose yours with the arrows over the picture.

### Your own radio

1. Plug the radio in by USB and choose **USB Joystick (HID)** on its screen.
2. With a TX12 radio controller in the inventory the setup opens by itself the first time, in a calm moment. The game names an action, you press what you want to do it with. Any step can be skipped. To do it again: **Drone control...**, **Step by step**.
3. Move the sticks: the picture must do the same. If it does not, press **Set up sticks** and move what the arrow shows.
4. Put the throttle in the middle to take over the height.

- Radios with EdgeTX or OpenTX need no setup of the sticks: RadioMaster TX12, TX16S, Boxer, Pocket and Zorro, Jumper, TBS Tango 2.
- Any other one, the DJI FPV Remote 3 too, is set up once. The mod remembers each device.
- Buttons and switches are yours to assign, in **Buttons and switches**. A switch is seen only when the radio sends it on CH5-CH8. All of this can be skipped, the keys keep working.
- Each end of a switch is an action of its own, and every action can have a second input.
- **To land** hold both sticks down and towards each other for a second. It works on a gamepad too.

### The first flight

The window on the left stays until you have tried every marked row and held each stick. Until then dropping, landing, letting go and changing the control are only tries, and the bomb is safe. The window says how to leave before that.

The window can be dragged. Its cross or **Close** puts it away for good with this controller, and every button is live at once. **Don't show again** puts it away for every controller: tick **Flight hint window** in Options → Mods to bring it back. In Project Viewpoint the cursor is free while the window is open, so the mouse does not look around until it is closed.

### Input overlay

**Input overlay** in Options → Mods shows what you press in the lower right corner of the goggles: the keys and the mouse, a gamepad or one of the radios. Made for videos and for learning, off by default.

## Battery

One full battery lasts a hovering drone:

| Drone | Hovering | Full speed |
|---|---|---|
| Scout drone | 6:00 min | 2:24 min |
| FPV drone 7″ | 4:27 min | 1:47 min |
| FPV drone 15″ | 3:38 min | 1:27 min |

- Two batteries last twice as long.
- Full speed spends 150% more, a full load 100% more, climbing a little more, a camera for the dark 15% more.
- A landed drone keeps listening: a full battery lasts 24 game hours. A flat one goes silent.
- An empty battery in flight means a fall, for the Scout too.

## Range and signal

![link](https://images.steamusercontent.com/ugc/17562321589808047835/220F74E5F5B634839389A0B45504C68B247C9B25/)

| What | Effect on range |
|---|---|
| Base range | FPV 130 tiles, Scout 150 tiles |
| Each floor the pilot is above the ground | +40% |
| Drone 30 m up | +60% |
| Full load | 50% of the range is left |
| Each wall, floor or roof between you and the drone | −10% |
| Window or doorway on the way | about half of a wall |
| Drone underground | no signal |

The loaded world is a ceiling of its own: about 128 tiles at 1920x1080, 80 at 1280x720, 68 in multiplayer.

Near the edge of the range the picture starts to freeze. Past it the link breaks and the drone falls.

## Bombs and drops

![drop](https://images.steamusercontent.com/ugc/10147255375498706671/3A018E7CFE8CCEE1949C3C8FF79E53A1E1686CBC/)

Anything that burns, bangs, smokes or makes noise can go under an FPV drone: pipe and aerosol bombs, Molotovs, traps, smoke, firecrackers, noise makers and grenades from other mods. The weight it can carry is in [the table](#the-drones).

- **With the drop system** up to 3 devices, **Space** lets one go, the drone comes back.
- **Without it** one device, and the drone is lost with it.

![mp_strike](https://images.steamusercontent.com/ugc/9667524449076337350/65E0B0B1B8ED16E834B2258D25F3C3B52E31F14D/)

A device keeps the speed of the drone and falls longer from higher up, so aim ahead. On the ground it behaves as if thrown: plain ones go off, timers count down, sensors and remotes wait.

![bombs](https://images.steamusercontent.com/ugc/12214491387825516889/8FBB57B6A7A66F9D496037E4A3A64D6673D02544/)

### Accuracy and trajectory

![aim](https://images.steamusercontent.com/ugc/10628815195951851696/6945F81FBF4A6C531A16B17B4F3ED16EBD9F36A1/)

A beginner's drop can miss by up to 1.2 tiles from 15 m. A lower drop misses less. The error shrinks with the piloting skill and is gone at level 10.

From piloting level 3 hold **Right mouse button** to see where a device would fall. The drone flies 35% slower meanwhile.

## Explosions

Every explosion in the game, not only from drones, has fire, debris and smoke. It leaves scorch marks and breaks windows nearby. In multiplayer a blast always hurts whoever threw or dropped the device, and other players only when a weapon could hurt them too: PvP is on at the server, and either of the two has turned PvP safety off or the server has no safety system.

An explosion right by a tall metal fence, within 1.5 m of it, bends it away by one of the game's own stages: wire, bar and divider fences. One grenade only tilts it. More of them lean it further, up to stage 2 of 3, and only at 3 does the fence come down.

Doors, gates and garage doors within half of the device's blast range lose health, closed or open: the closer, the more. An ordinary door goes from one pipe bomb nearby, a metal one takes at least two, a locked security door more. The damage stays, so bombs add up. Planks, bars and metal sheets on a door or a window take the blast first and protect what is behind them. Wooden and low fences near the blast break, player-built ones by their own health. A wall in between protects all of these, a window or a doorway half as much. `Explosions break doors and wooden fences` sets the strength, 100% by default, 0 turns it off. Your own base is not spared. On a server the sledgehammer settings apply to doors and wooden fences hit by a blast as well, and another player's safehouse is safe. Walls stay standing.

An explosion within 3.5 m of a car damages it part by part, and where it lands decides what it can reach. On the hood: the hood, the windscreen, the front windows and the engine under it, much less while the hood is sound. Beside the car: the wheels, windows and doors of that side. On the road in front or behind: the lights and wheels of that end. At a front corner the engine takes a little too. The nearest parts suffer most and a wall in between takes the blast. Sound bodywork takes half of it for what lies under: the hood for the engine, the trunk lid and rear doors for the fuel tank. One pipe bomb leaves a car you can repair and never sets a sound tank on fire, several direct hits make a wreck. The strength is 100% in Sandbox, 0 turns it off.

A fuel tank below half its condition is holed. A hit like that spills fuel and can set it on fire, up to 50% for a ruined tank, less for a lighter hit. The fire goes on for over a minute under the car, does not spread, and ruins its glass and tyres first. Put it out or drive off it and the damage stops. What lies inside stays. A burnt car keeps its rust and soot.

Whoever stays in a burning car loses health: hardly any in the first ten seconds, then faster and faster, with burns after half a minute and death after about a minute. Get out, or drive off the fire. The heat is 100% in Sandbox, 0 turns it off.

A blast within 8 m of a flying drone rocks it and jolts the view from its camera. The flight itself does not change.

A blast within 4 m of a flying drone also takes health off it: 100 right at the blast, less the farther it is, height included. Your own drop counts: a bomb let go from 2 or 2.5 m catches the drone it fell from. A wall or a floor in between protects it, a window half as much. Fire and smoke take no health.

Effects can be set to Full, Light or Off in Options → Mods, and the shaking can be switched off there.

## Losing control and crashes

![fall](https://images.steamusercontent.com/ugc/10292850496454766440/1428AC00DC16E480AEBBDC8DC122AEA427136DA8/)

**Mouse wheel click** drops the control at once. A wound does the same, and so does taking off the goggles or putting the controller away.

- The **Scout** stays in the air until its battery is empty. Dial its frequency and take it back. A friend with a TX12 radio controller can take it too.
- An **FPV drone** falls.

![hover](https://images.steamusercontent.com/ugc/17855763383053323151/9572CA57EFD4A4A7FE0C7969D1312EE9A9139FA4/)

| Fall from | Chance to break |
|---|---|
| 5 m | 28% |
| 10 m | 63% |
| 15 m and higher | 96% |

A broken drone is gone with everything on it, and its devices scatter and go off. One that survives lies where it fell, ready to be picked up.

### A bomb goes off on impact

A drone with a bomb which flies hard into the ground, a wall, a vehicle or somebody goes off right there. A landing and a slow bump do nothing, and the first 3 seconds in the air are safe, so you can take off next to yourself. Sandbox Options can switch this off.

## Noise

- Zombies hear a low drone up to 25 tiles away. A fast one is louder, a high one quieter.
- You hear the rotors up to 90 tiles away.
- Each drone has its own voice. The rotors spin up before it climbs; touch the controls and it leaves at once.
- It is loudest taking off, moving and climbing. Hovering is quieter, coming down quieter still, and after landing the motors wind down.

## Weather

![weather](https://images.steamusercontent.com/ugc/10464492025714611095/71FAB2CF14638B59DD41CB404F7DBEE5B3EE7034/)

The wind leans the drone and carries a hovering one off. Downwind it is up to 15% faster, upwind slower. Rain and snow make it stronger. There is no wind indoors or under a roof, and it is weak right above the ground.

## Being shot down

![defend](https://images.steamusercontent.com/ugc/14423877412562540285/8DCDB08EE23FEB3B3559B9253960E2B8748DE4B0/)

In Project Viewpoint, hold the right mouse button and put the crosshair on the drone. Left-click to shoot or swing a melee weapon if the drone is within reach. Sparks show where you hit it.

Aim a firearm at a drone in the air: it gets marked and the shot rolls the game's usual odds, lower for its small size, height and speed. A wall stops the bullet, a window does not.

A weapon in the hand works too, on a drone flying next to you and no higher than 2.5 m: take the combat stance, point at the drone or just beside it and swing. A bat takes about 2 swings, a lighter weapon more. A hanging drone is not missed, a moving one can be.

A drone has 100 health: a pistol takes about 3 hits, a rifle 2, a shotgun 1 or 2. With two batteries a hit has a 20% chance to burn one out instead.

Zombies claw at a drone flying lower than 2 m, if they are not busy chasing somebody. About three blows break it.

A damaged drone leaves a thin trail of smoke in flight, thicker the less health it has. None while it lands or lies on the ground.

## Repair

![repair](https://images.steamusercontent.com/ugc/16415541121732588832/532B5CB2B47771E3DBE64DB8E293170BC8B3D3A1/)

A damaged drone which made it home can be repaired. You need a screwdriver, any kind, and it is not used up, and Scrap Electronics. No skill is needed. There are three ways:

- **Repair** in the drone window.
- Right-click the drone, in the inventory or on the ground, **Repair**.
- The crafting menu, **Repair a Drone**.

**Repair** is there on a whole drone too, greyed out. The crafting recipe takes one Scrap Electronics at a time.

One Scrap Electronics gives back 35% of the condition and takes 3 s. From the window or the right-click menu the character goes on until the drone is whole or the scrap runs out. A drone broken in the air is gone, there is nothing to repair. A burnt-out battery is not repaired either: take it off and put in another one.

## Night vision and thermal

![night](https://images.steamusercontent.com/ugc/16182561328598518332/5AC5E965A2891C5CB2DEDA5BB861ACE9334DCA8A/)

Install a camera in the drone window and press **N** in flight. Night vision gives a green picture, thermal a grey one where warm bodies glow. A drone carries one of the two.

A drone in the air is faintly lit, so you can find it on dark ground and in the thermal picture. Only the look: it lights nothing around it. Sandbox Options can switch this off.

## Piloting skill

![piloting](img/piloting_en.jpg)

A skill of its own with 10 levels. It is in the character window, on the Skills tab under Drones. Point at a level to see your experience. The skill grows from use: no book or magazine is needed.

A level brings:

- Up to 30% faster flight and 40% faster fitting at level 10.
- More accurate drops.
- Level 2: take off from the hand.
- Level 3: trajectory sense.

| Experience for | Amount |
|---|---|
| A zombie killed by your drone's bomb | 10 |
| A player | 30 |
| An animal | 4 |
| Building a camera | 10 |
| Building a drop system | 8 |
| First time a part goes into a place on a drone | 3 |
| Every 50 tiles flown | 1 |

Police officers start at level 1, veterans at level 2.

## Multiplayer

![mp_watch](https://images.steamusercontent.com/ugc/11530168587535377211/A667ED3827F70683DB46BA8A93F78EE0A5EAE95F/)

Anyone with goggles can dial a drone's frequency and watch, only the pilot steers.

![mp_relay](https://images.steamusercontent.com/ugc/10272250223317626387/6FF4245964B3076DD7D5DA26F58552389E996403/)

Let go of a Scout, and a friend with a controller can take it over in the air.

## Drone pilots of Project A-Life

With the [Project A-Life](https://steamcommunity.com/sharedfiles/filedetails/?id=3803984183) mod, a police, sheriff, army or state police squad has a 30% chance to get a drone pilot.

- By day and in the open he sends a Scout up, his gun on his back and the controller in his hands. Some of the squad stand around him, he leaves distant threats to them and takes his own gun when a threat comes close or he is hit. While two of his people are still at work somewhere, he keeps flying even with no guard beside him.
- The drone searches in laps, in long spokes or in a fan, a different way each time. A patrol that finds nothing lasts up to 6 minutes. Somebody it has seen it follows for as long as there is charge for the way back and the Scout radio reaches, even with the pilot far behind.
- His squad talks him onto you: when one of them sees you or has just lost you, the drone flies there, even from a search elsewhere or on its way home. If that is farther than his radio reaches, the pilot puts the controller away and runs that way.
- Only the pilot brings the drone back. While he is fighting it hangs where it is, and it falls if the charge runs out.
- Far from players it stays 10 m up and sees wider. Near a player it comes down to about 6.5 m: you see it on your screen and you can shoot at it. It flies over houses, and climbs higher after a hit.
- While the squad is stopping you for a talk, he does not take off.
- If the drone sees somebody the squad is hostile to, the pilot says on the radio where they are and which way they go, and the free ones run after you for as long as the drone has you in sight; the guards stay with him. Under a roof or the crown of a big leafy tree you are not seen from above.
- Run into a building in front of it and the door is where you were last seen: the squad hears it at once. The drone circles the house for 45 seconds and comes down to the windows to look in. Crouch, close the curtains or stay away from the glass. If it sees you through a window, the search goes on longer.
- Down at a window the drone is within reach: a zombie can claw it, and you can hit or shoot it (from inside, open or break the window first). The pilot pulls it up when anyone comes close or it takes a hit, and after three scares he looks from above only. The **pilots look into windows** option turns this off.
- When it loses you, it takes a short look around the way you were going. Nothing: the pilot flies it back and goes with the squad to where you were last seen.
- His drone is an ordinary one: you hear it and you can shoot it down. He has no spare: once it is down he does not fly again.
- Kill the pilot and the Scout stays hanging in the air. The controller on his body is already tuned to it.

### They shoot at your drone

People of Project A-Life with a gun stop and shoot at a drone of somebody hostile to them, up to four at once. For five minutes after an attack on them, by a drone or by a person, every player's drone nearby counts as hostile. Against a drone they keep 15% of their usual accuracy; 0 in Sandbox Options and they do not shoot at drones.

### Army FPV

The drone pilot of a guard, cordon, special forces or other army squad has, with a 35% chance, one FPV 7″ with a pipe bomb as well. Police have none.

- It takes off only against a player the squad is hostile to, and not at once: first the squad keeps sight of you for about 10 seconds. Not at night, not while you are under a roof, and not when you are within 14 tiles of the pilot or next to his own people.
- The FPV comes round from one side, lines up for a moment and dives, leading you. For the last half second the pilot cannot correct: change direction sharply. When he sees he would miss, he comes round again.
- A direct hit means a deep wound with glass in it and you are knocked down. The pipe bomb's fragments, as from a thrown one, wound everybody within 7 tiles.
- Get under a roof or a big tree and he brings the drone back for another time. Or shoot it down: the bomb goes off where it falls.
- While the FPV is up the pilot cannot let go of the controller, and his Scout hangs without him. With somebody close to him he sets the FPV down hard; if he is grabbed, it falls.
- Kill the pilot before he has flown it and the loaded drone is on his body.

## Sandbox options

The server or world owner can change all of this on the **Drones Ukrainian Edition** page.

| Option | Default |
|---|---|
| FPV drone range in tiles | 130 |
| Scout range in tiles | 150 |
| Standby: game hours a landed drone waits on a full battery (0 = no drain) | 24 |
| Range left with a full load, % | 50 |
| Extra range per floor of the pilot, % | 40 |
| Extra range with the drone 30 m up, % | 60 |
| Range lost to every wall or roof on the way, % (0 = walls do not matter) | 10 |
| Hover time of a Scout on one battery, real minutes | 6 |
| Extra battery drain with a full load, % | 100 |
| Extra battery drain at full speed, % | 150 |
| Zombies hear a low drone, tiles (0: they do not) | 25 |
| You hear the rotors, tiles (0: silent) | 90 |
| Wind and rain pushing drones, % (0 = off) | 100 |
| Allow payloads | on |
| Spawn equipment in loot | on |
| Explosions leave scorch marks | on |
| Explosions break windows | on |
| Explosions bend metal fences | 2 |
| Explosions damage cars, % (0 = off) | 100 |
| Fuel tank fires after an explosion, % (0 = never) | 50 |
| Heat in a burning car, % (0 = off) | 100 |
| Explosions break doors and wooden fences (%) | 100 |
| Night vision and thermal cameras | on |
| Faint light on a flying drone at night | on |
| Piloting skill: experience, levels and their bonuses | on |
| Piloting experience, % | 100 |
| Flight speed bonus at level 10, % | 30 |
| Fitting speed bonus at level 10, % | 40 |
| Drop error of a beginner from 15 m, tiles (0: drops never miss) | 1.2 |
| Part of the drop error gone at level 10, % | 100 |
| Trajectory sense (hold aim in flight) | From a piloting level |
| Piloting level for trajectory sense | 3 |
| Slower flight while the trajectory is shown, % | 35 |
| Piloting XP multiplier (used when the global multiplier is off) | 1.0 |
| Flying drones can be shot down | on |
| Zombies claw at low drones | on |
| Bombs go off on impact | on |
| Seconds in the air before the bomb is armed | 3 |
| Drone health | 100 |
| Repair: condition one electronics scrap gives back, % | 35 |
| Damage to a drone from a nearby explosion | 100 |
| Chance to pierce a battery, % | 20 |
| Aim penalty per metre of height | 2 |
| Project A-Life: police and army squads with a drone pilot, % | 30 |
| Project A-Life: army pilots with a loaded FPV 7″, % | 35 |
| Project A-Life: NPCs shoot at hostile drones, accuracy, % | 15 |
| Project A-Life: drone pilots look into windows | on |

## Compatibility

- Build 42.23 and newer, needs ZombieBuddy.
- Multiplayer: the mod has no player limit. Tested with two players on a local server, not yet on a big one. The cameras for the dark, the blast shake and the piloting skill are tested only in single player.
- [Project Viewpoint](https://steamcommunity.com/sharedfiles/filedetails/?id=3809306528): the goggles show the same 3D world, from a camera under the drone. With the casual control the mouse turns the camera around and straight down, **W** flies where it looks, the arrows turn the drone with the camera. With the [realistic](#control) one the camera is fixed to the nose, the mouse tilts the drone and the wheel tilts the camera; with a gamepad or a radio the mouse looks around. **Home** shows the drone from behind. Speed, tilt, wind and drops are the same as without Viewpoint. Night vision and the thermal camera work there too; with an Iris shader pack chosen in Viewpoint the thermal picture is only grey, warm bodies do not stand out. On foot you see the flash, the fire and the smoke of an explosion in the 3D world too, and walls hide them. Look at a drone on the ground and Viewpoint lists what can be done with it: launch it, open its window, put on the parts you carry, take them off. The wheel chooses, the **F** key of Viewpoint does it, and several parts wait in line. The hints of Viewpoint name the keys in Latin letters whatever the keyboard layout is.
- Works in existing saves. New loot appears in places you have not opened yet.

---

Questions and ideas: write in the comments on the [Steam page](https://steamcommunity.com/sharedfiles/filedetails/?id=3861357180). The mod is free: [support it on Ko-fi](https://ko-fi.com/panlipton).

Made in Ukraine by PanLipton 💙💛
