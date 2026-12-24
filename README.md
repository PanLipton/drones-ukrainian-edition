**English** · [Українська](README.uk.md) · [中文](README.zh.md)

# Drones Ukrainian Edition: full guide

A Project Zomboid Build 42 mod: a radio, FPV goggles and drones you really fly. The camera goes with the drone, your body stays behind.

**[Get it in the Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3861357180)**

![banner](https://images.steamusercontent.com/ugc/10916821067040850674/07C08C4D971EA4AA4281C2CA8380C8D964CF3095/)

**Contents:** [Getting started](#getting-started) · [Where to look](#where-to-look) · [Magazines](#magazines) · [The drones](#the-drones) · [Fitting parts](#fitting-parts) · [Crafting](#crafting) · [Controller and frequencies](#controller-and-frequencies) · [Flying](#flying) · [Battery](#battery) · [Range and signal](#range-and-signal) · [Bombs and drops](#bombs-and-drops) · [Explosions](#explosions) · [Losing control and crashes](#losing-control-and-crashes) · [Noise](#noise) · [Weather](#weather) · [Being shot down](#being-shot-down) · [Repair](#repair) · [Night vision and thermal](#night-vision-and-thermal) · [Piloting skill](#piloting-skill) · [Multiplayer](#multiplayer) · [Sandbox options](#sandbox-options) · [Compatibility](#compatibility)

## Getting started

1. Subscribe to the mod and to [ZombieBuddy](https://steamcommunity.com/sharedfiles/filedetails/?id=3619862853). On the first start ZombieBuddy asks you to allow this mod: without that the camera cannot leave your character.
2. Find a TX12 radio controller, FPV goggles, a drone and a battery. See [where to look](#where-to-look).
3. Keep the goggles and the controller in your main inventory, not in a bag.
4. Right-click the drone, **Inspect**, install a battery. One is enough.
5. Set the drone on the ground, right-click it, **Launch**. The goggles and the controller go on by themselves.
6. Press **?** in flight for the help screen.

You cannot take off from a vehicle or from underground.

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
| **Mouse wheel click** | Emergency: drop the control |

- By default **W** always flies up the screen and the nose turns by itself. **Sticks of a real quadcopter** in Options → Mods makes it fly where the nose points.
- **Home** switches between the view of the drone and the view from its lens.
- From piloting level 2 a drone takes off from your raised hand. Before that, set it on the ground.
- **End** lands. It will not land on a sloped roof.
- While you fly, your character stands still and cannot react. Have somebody watch your back.

### Indoors

A drone flies through doorways, open doors and open or broken windows. Walls, fences, closed doors and ceilings stop it.

![floors](https://images.steamusercontent.com/ugc/10135918243005302678/2314F8238893649519867A4966B9EA5AF02FA0AB/)

![window](https://images.steamusercontent.com/ugc/15629858950019818490/95E0ADBC53C0CDC47C7E3BEAB22D162CEAAC2971/)

![window_drop](https://images.steamusercontent.com/ugc/9423490682127363161/0CD3E261A49C93BCB0B17760FCA111DB8A07A1D6/)

![window_home](https://images.steamusercontent.com/ugc/15183106945429223042/113D9767D39C8A16041CD20CC9EEE161D1C8906C/)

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

![link](https://images.steamusercontent.com/ugc/13973091448102211975/220F74E5F5B634839389A0B45504C68B247C9B25/)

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

![drop](https://images.steamusercontent.com/ugc/17308722592703914631/3A018E7CFE8CCEE1949C3C8FF79E53A1E1686CBC/)

Anything that burns, bangs, smokes or makes noise can go under an FPV drone: pipe and aerosol bombs, Molotovs, traps, smoke, firecrackers, noise makers and grenades from other mods. The weight it can carry is in [the table](#the-drones).

- **With the drop system** up to 3 devices, **Space** lets one go, the drone comes back.
- **Without it** one device, and the drone is lost with it.

![mp_strike](https://images.steamusercontent.com/ugc/11196670433759015914/65E0B0B1B8ED16E834B2258D25F3C3B52E31F14D/)

A device keeps the speed of the drone and falls longer from higher up, so aim ahead. On the ground it behaves as if thrown: plain ones go off, timers count down, sensors and remotes wait.

![bombs](https://images.steamusercontent.com/ugc/17418346237653841891/8FBB57B6A7A66F9D496037E4A3A64D6673D02544/)

### Accuracy and trajectory

![aim](https://images.steamusercontent.com/ugc/10628815195951851696/6945F81FBF4A6C531A16B17B4F3ED16EBD9F36A1/)

A beginner's drop can miss by up to 1.2 tiles from 15 m. A lower drop misses less. The error shrinks with the piloting skill and is gone at level 10.

From piloting level 3 hold **Right mouse button** to see where a device would fall. The drone flies 35% slower meanwhile.

## Explosions

Every explosion in the game, not only from drones, has fire, debris and smoke. It leaves scorch marks and breaks windows nearby.

An explosion right by a tall metal fence, within 1.5 m of it, bends it away by one of the game's own stages: wire, bar and divider fences. One grenade only tilts it. More of them lean it further, up to stage 2 of 3, and only at 3 does the fence come down. Wooden fences and walls stay as they are.

A blast within 8 m of a flying drone rocks it and jolts the view from its camera. The flight itself does not change.

A blast within 4 m of a flying drone also takes health off it: 100 right at the blast, less the farther it is, height included. Your own drop counts: a bomb let go from 2 or 2.5 m catches the drone it fell from. A wall or a floor in between protects it, a window half as much. Fire and smoke take no health.

Effects can be set to Full, Light or Off in Options → Mods, and the shaking can be switched off there.

## Losing control and crashes

![fall](https://images.steamusercontent.com/ugc/16240626429876033312/1428AC00DC16E480AEBBDC8DC122AEA427136DA8/)

**Mouse wheel click** drops the control at once. A wound does the same, and so does taking off the goggles or putting the controller away.

- The **Scout** stays in the air until its battery is empty. Dial its frequency and take it back. A friend with a TX12 radio controller can take it too.
- An **FPV drone** falls.

![hover](https://images.steamusercontent.com/ugc/16185667701674691448/9572CA57EFD4A4A7FE0C7969D1312EE9A9139FA4/)

| Fall from | Chance to break |
|---|---|
| 5 m | 28% |
| 10 m | 63% |
| 15 m and higher | 96% |

A broken drone is gone with everything on it, and its devices scatter and go off. One that survives lies where it fell, ready to be picked up.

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

![night](https://images.steamusercontent.com/ugc/13774911025082037733/5AC5E965A2891C5CB2DEDA5BB861ACE9334DCA8A/)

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

![mp_watch](https://images.steamusercontent.com/ugc/12900056839093613829/A667ED3827F70683DB46BA8A93F78EE0A5EAE95F/)

Anyone with goggles can dial a drone's frequency and watch, only the pilot steers.

![mp_relay](https://images.steamusercontent.com/ugc/10500193817677393768/6FF4245964B3076DD7D5DA26F58552389E996403/)

Let go of a Scout, and a friend with a controller can take it over in the air.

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
| Drone health | 100 |
| Repair: condition one electronics scrap gives back, % | 35 |
| Damage to a drone from a nearby explosion | 100 |
| Chance to pierce a battery, % | 20 |
| Aim penalty per metre of height | 2 |

## Compatibility

- Build 42.23 and newer, needs ZombieBuddy.
- Multiplayer: the mod has no player limit. Tested with two players on a local server, not yet on a big one. The cameras for the dark, the blast shake and the piloting skill are tested only in single player.
- Works in existing saves. New loot appears in places you have not opened yet.

---

Questions and ideas: write in the comments on the [Steam page](https://steamcommunity.com/sharedfiles/filedetails/?id=3861357180). The mod is free: [support it on Ko-fi](https://ko-fi.com/panlipton).

Made in Ukraine by PanLipton 💙💛
