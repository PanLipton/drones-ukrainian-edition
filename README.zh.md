[English](README.md) · [Українська](README.uk.md) · **中文**

# Drones Ukrainian Edition：完整指南

Project Zomboid Build 42 模组：遥控器、FPV 眼镜和真正要你亲手驾驶的无人机。镜头跟着无人机走，身体留在原地。

> 本模组的游戏内文字只有英文和乌克兰文，暂无中文。所以指南里的模组物品、按钮和选项保留英文名称，和你在游戏里看到的一样。原版游戏的东西用中文名称。

**[在 Steam 创意工坊订阅](https://steamcommunity.com/sharedfiles/filedetails/?id=3861357180)**

![banner](https://images.steamusercontent.com/ugc/10916821067040850674/07C08C4D971EA4AA4281C2CA8380C8D964CF3095/)

**目录:** [快速上手](#快速上手) · [在哪里找](#在哪里找) · [杂志](#杂志) · [三种无人机](#三种无人机) · [安装部件](#安装部件) · [制作](#制作) · [遥控器和频率](#遥控器和频率) · [飞行](#飞行) · [电池](#电池) · [航程和信号](#航程和信号) · [炸弹和投掷](#炸弹和投掷) · [爆炸](#爆炸) · [失控和坠机](#失控和坠机) · [噪音](#噪音) · [天气](#天气) · [被击落](#被击落) · [修理](#修理) · [夜视和热成像](#夜视和热成像) · [驾驶技能](#驾驶技能) · [多人游戏](#多人游戏) · [沙盒选项](#沙盒选项) · [兼容性](#兼容性)

## 快速上手

1. 订阅本模组和 [ZombieBuddy](https://steamcommunity.com/sharedfiles/filedetails/?id=3619862853)。第一次启动时 ZombieBuddy 会询问是否允许本模组：不允许的话，镜头无法离开角色。
2. 找到 TX12 radio controller（遥控器）、FPV goggles（眼镜）、一架无人机和一块电池。见[在哪里找](#在哪里找)。
3. 眼镜和遥控器要放在主物品栏里，不能放在包里。
4. 右键点击无人机，选 **Inspect**，装上电池。一块就够。
5. 把无人机放在地上，右键点击它，选 **Launch**。眼镜和遥控器会自动戴上、拿出。
6. 飞行中按 **?** 查看操作说明。

在车辆上或地下无法起飞。

## 在哪里找

| 地点 | 概率 |
|---|---|
| 军用储物柜和军用仓库 | 最高 |
| 电子产品商店 | 较低 |
| 警车后备箱和手套箱 | 很少见 |
| 衣柜 | 极少见 |

投掷系统和两种相机也可能直接以成品出现。无人机越大越稀有。

## 杂志

![magazines](img/magazines_en.jpg)

两本杂志教你为无人机制作装备。读过一次，配方就归你了。

| 杂志 | 教什么 |
|---|---|
| **Ukrainian Experience** | 夜视相机、热成像相机、把侦察无人机改装成 FPV drone 7″ |
| **Ukrainian Experience • Advanced Edition** | Drone drop system（投掷系统） |

两本都能在军用剩余物资的书刊里、电子产品商店的杂志架上找到，偶尔也出现在普通杂志架上。第二本更稀有。每个配方需要什么，见[制作](#制作)。

## 三种无人机

| 无人机 | 重量 | 最高速度（格/秒） | 可载重 |
|---|---|---|---|
| Scout drone | 0.8 | 4 | 无 |
| FPV drone 7″ | 1 | 7 | 1.6 |
| FPV drone 15″ | 1.9 | 5 | 4.5 |

Scout drone（侦察无人机）不能挂载任何东西，但飞得最远，没有飞手也能悬停在空中。两种 FPV 无人机可以挂装置，你一松手它们就会掉下来。

无人机最高能爬升到 30 米。

## 安装部件

右键点击无人机，选 **Inspect**。窗口里显示它的状况、航程、飞行时间、载重，以及可以安装部件的每个位置。角色亲手安装，装上的东西都能在模型上看到。

| 部件 | 时间 | 说明 |
|---|---|---|
| 电池 | 2.5 秒 | 游戏里的普通电池。两个电池位，每块电量分别保存 |
| 投掷系统 | 3.5 秒 | 只限 FPV 无人机 |
| 夜间相机 | 2 秒 | 每架无人机一个 |
| 炸弹、手榴弹等 | 1 秒 | 有投掷系统最多 3 个，没有则 1 个 |

以上是新手所需时间。拆下部件花的时间相同。

## 制作

| 成品 | 材料 | 从哪里学会 |
|---|---|---|
| Night Vision Camera（夜视相机） | 相机或高端相机、电子废料、管道胶带、制作台面 | Ukrainian Experience |
| Thermal Camera（热成像相机） | 相机或高端相机、电子废料、管道胶带、制作台面 | Ukrainian Experience |
| 把侦察无人机改装成 FPV drone 7″ | 侦察无人机、电子废料、管道胶带 | Ukrainian Experience |
| Drone drop system | 电子废料、铁丝、制作台面 | Ukrainian Experience • Advanced Edition |
| 修好的无人机（[修理](#修理)） | 受损的无人机、电子废料、螺丝刀 | 一开始就会 |

改装后的侦察无人机保留原来的电池、频率和损伤。

## 遥控器和频率

- 每架无人机有自己的频率，5645 到 5945 MHz。可以在无人机窗口里修改。
- TX12 radio controller 可以挂在腰带上。拿在手里，瞄准并点击即可打开。
- 输入频率后按 **Connect** 驾驶应答的那架无人机，按 **Watch only** 只看它的画面。
- 和无人机 **Pair**（配对）后，遥控器会记住它。最多记住 8 架。
- 遥控器显示所调无人机的电量和大致距离。
- 停在远处的无人机，即使在已加载的世界之外，只要信号够得到，也能用遥控器唤醒并起飞。

## 飞行

![fit](https://images.steamusercontent.com/ugc/15285829642596326490/8591C04FACE71822270A08500B092FC7BF533849/)

| 按键 | 作用 |
|---|---|
| **W** | 向前飞 |
| **S** | 向后飞 |
| **A** | 向左飞 |
| **D** | 向右飞 |
| **←** | 向左倾斜 |
| **→** | 向右倾斜 |
| **↑** | 爬升 |
| **↓** | 下降 |
| **空格** | 投下一个装置 |
| **End** | 降落 |
| **鼠标右键** | 显示弹道（按住） |
| **Home** | 镜头：跟随无人机或第一人称 |
| **N** | 夜间相机：开 / 关 |
| **?** | 帮助 |
| **点击鼠标滚轮** | 紧急：放弃控制 |

- 默认情况下，**W** 永远朝屏幕上方飞，机头自动转向。在游戏选项 → 模组里打开 **Sticks of a real quadcopter**，无人机就朝机头方向飞。
- **Home** 在无人机视角和它的镜头视角之间切换。
- 驾驶技能 2 级起，无人机可以从你举起的手上起飞。在那之前要先放在地上。
- **End** 降落。无法降落在斜屋顶上。
- 飞行时角色原地不动，无法做出反应。最好让队友帮你看着背后。

### 室内

无人机能穿过门框、打开的门、打开或打碎的窗户。墙壁、栅栏、关着的门和天花板会挡住它。

![floors](https://images.steamusercontent.com/ugc/10135918243005302678/2314F8238893649519867A4966B9EA5AF02FA0AB/)

![window](https://images.steamusercontent.com/ugc/15629858950019818490/95E0ADBC53C0CDC47C7E3BEAB22D162CEAAC2971/)

![window_drop](https://images.steamusercontent.com/ugc/9423490682127363161/0CD3E261A49C93BCB0B17760FCA111DB8A07A1D6/)

![window_home](https://images.steamusercontent.com/ugc/15183106945429223042/113D9767D39C8A16041CD20CC9EEE161D1C8906C/)

## 电池

一块满电池能让悬停的无人机坚持：

| 无人机 | 悬停 | 全速飞行 |
|---|---|---|
| Scout drone | 6:00 分钟 | 2:24 分钟 |
| FPV drone 7″ | 4:27 分钟 | 1:47 分钟 |
| FPV drone 15″ | 3:38 分钟 | 1:27 分钟 |

- 两块电池能飞两倍时间。
- 全速飞行多耗 150%，满载多耗 100%，爬升略多一些，夜间相机多耗 15%。
- 降落后的无人机仍在待机收信号：满电池能撑 24 游戏小时。没电的无人机不再应答。
- 飞行中电量耗尽就会坠落，侦察无人机也一样。

## 航程和信号

![link](https://images.steamusercontent.com/ugc/13973091448102211975/220F74E5F5B634839389A0B45504C68B247C9B25/)

| 条件 | 对航程的影响 |
|---|---|
| 基础航程 | FPV 130 格，侦察无人机 150 格 |
| 飞手每高出地面一层 | +40% |
| 无人机在 30 米高处 | +60% |
| 满载 | 只剩 50% 的航程 |
| 你和无人机之间每一面墙、地板或屋顶 | −10% |
| 途中的窗户或门框 | 大约算半面墙 |
| 无人机在地下 | 没有信号 |

已加载的世界本身也是上限：1920x1080 下约 128 格，1280x720 下约 80 格，多人游戏中约 68 格。

接近航程边缘时画面开始卡顿。超出后信号中断，无人机坠落。

## 炸弹和投掷

![drop](https://images.steamusercontent.com/ugc/17308722592703914631/3A018E7CFE8CCEE1949C3C8FF79E53A1E1686CBC/)

能烧、能炸、能冒烟或能出声的东西都能挂在 FPV 无人机下面：管状炸弹和气雾炸弹、燃烧瓶、陷阱、烟雾弹、鞭炮、噪音诱饵，以及其他模组的手榴弹。能载多重见[三种无人机](#三种无人机)。

- **有投掷系统**：最多 3 个装置，按 **空格** 投下一个，无人机可以飞回来。
- **没有投掷系统**：只能带一个装置，无人机跟它一起没了。

![mp_strike](https://images.steamusercontent.com/ugc/11196670433759015914/65E0B0B1B8ED16E834B2258D25F3C3B52E31F14D/)

装置带着无人机的速度飞出去，投得越高下落时间越长，所以要提前瞄准。落地后和手扔的一样：普通的直接起爆，定时的开始倒数，感应和遥控的原地等待。

![bombs](https://images.steamusercontent.com/ugc/17418346237653841891/8FBB57B6A7A66F9D496037E4A3A64D6673D02544/)

### 准度和弹道

![aim](https://images.steamusercontent.com/ugc/10628815195951851696/6945F81FBF4A6C531A16B17B4F3ED16EBD9F36A1/)

新手从 15 米投下，最多可能偏 1.2 格。投得越低偏得越少。偏差随驾驶技能缩小，10 级时完全消失。

驾驶技能 3 级起，按住 **鼠标右键** 可以看到装置的落点。这期间无人机飞得慢 35%。

## 爆炸

游戏里的每一次爆炸（不只是无人机投的）都有火焰、碎片和烟雾，会留下焦痕，震碎附近的窗户。

紧挨着高铁栅栏（1.5 米以内）爆炸，会按游戏本身的几个阶段把它炸弯：铁丝网、铁栏杆和隔离栅栏。一颗手榴弹只会让它稍微倾斜，多来几颗歪得更厉害，最高到第 2 阶段（共 3 阶段），只有到第 3 阶段栅栏才会倒下。木栅栏和墙不受影响。

飞行中的无人机如果离爆炸 8 米以内，会被震得一晃，镜头画面也随之抖动。飞行本身不受影响。

离爆炸 4 米以内的飞行无人机还会掉耐久：爆心处掉 100，越远越少，高度也算在内。自己投的也算：从 2 或 2.5 米投下的炸弹会波及投它的无人机。中间隔着墙或楼板可以挡住，窗户能挡一半。火和烟不掉耐久。

特效可以在游戏选项 → 模组里设为 Full、Light 或 Off，画面抖动也能在那里关掉。

## 失控和坠机

![fall](https://images.steamusercontent.com/ugc/16240626429876033312/1428AC00DC16E480AEBBDC8DC122AEA427136DA8/)

**点击鼠标滚轮** 立刻放弃控制。受伤、摘下眼镜或收起遥控器也一样。

- **侦察无人机**会留在空中直到电池耗尽。调到它的频率就能重新接管，拿着 TX12 radio controller 的朋友也可以接手。
- **FPV 无人机**直接坠落。

![hover](https://images.steamusercontent.com/ugc/16185667701674691448/9572CA57EFD4A4A7FE0C7969D1312EE9A9139FA4/)

| 坠落高度 | 摔坏概率 |
|---|---|
| 5 米 | 28% |
| 10 米 | 63% |
| 15 米及以上 | 96% |

摔坏的无人机连同身上的东西一起报废，装置散落并起爆。没摔坏的会躺在原地，可以捡回来。

## 噪音

- 丧尸最远能在 25 格外听到低空无人机。飞得快更响，飞得高更安静。
- 你最远能在 90 格外听到旋翼声。
- 每种无人机有自己的声音。旋翼先加速，无人机才爬升；一碰摇杆它立刻起飞。
- 起飞、移动和爬升时最响。悬停时安静一些，下降更安静，降落后电机慢慢停转。

## 天气

![weather](https://images.steamusercontent.com/ugc/10464492025714611095/71FAB2CF14638B59DD41CB404F7DBEE5B3EE7034/)

风会让无人机倾斜，并把悬停的无人机吹走。顺风最多快 15%，逆风更慢。雨雪让风更猛。室内和屋顶下没有风，贴近地面时风很弱。

## 被击落

![defend](https://images.steamusercontent.com/ugc/14423877412562540285/8DCDB08EE23FEB3B3559B9253960E2B8748DE4B0/)

用枪瞄准空中的无人机：它会被标记，射击按游戏的常规命中率判定，但因为目标小、飞得高、移动快而更低。墙能挡住子弹，窗户挡不住。

手里的近战武器也行，打的是在你身边飞、高度不超过 2.5 米的无人机：进入战斗姿态，指向无人机或它旁边，挥击。球棒大约要打 2 下，更轻的武器要更多下。悬停的无人机不会打空，移动中的可能打空。

无人机有 100 点耐久：手枪大约 3 发，步枪 2 发，霰弹枪 1 到 2 发。装两块电池时，每次命中有 20% 的概率只打坏一块电池，而不掉耐久。

丧尸如果没在追别人，会去抓飞得低于 2 米的无人机，大约三下就能抓坏。

受损的无人机飞行时拖着一缕细烟，耐久越低烟越浓。降落时和停在地上时不冒烟。

## 修理

![repair](https://images.steamusercontent.com/ugc/16415541121732588832/532B5CB2B47771E3DBE64DB8E293170BC8B3D3A1/)

撑着飞回来的受损无人机可以修理。需要任意一种螺丝刀（不会消耗）和电子废料，不需要任何技能。有三种方法：

- 在无人机窗口里按 **Repair**。
- 右键点击无人机（物品栏里或地上），选 **Repair**。
- 在制作菜单里选 **Repair a Drone**。

完好的无人机上也有 **Repair**，只是灰色的。制作配方每次只用一份电子废料。

每份电子废料恢复 35% 的状况，耗时 3 秒。从窗口或右键菜单修理时，角色会一直修到无人机完好或废料用完。在空中被打爆的无人机就没了，没有东西可修。烧坏的电池也修不了：拆下来换一块。

## 夜视和热成像

![night](https://images.steamusercontent.com/ugc/13774911025082037733/5AC5E965A2891C5CB2DEDA5BB861ACE9334DCA8A/)

在无人机窗口里装上相机，飞行中按 **N**。夜视给出绿色画面，热成像给出灰色画面，活物会发亮。一架无人机只能装其中一种。

空中的无人机带一点微光，方便你在黑暗的地面和热成像画面里找到它。只是外观：它不会照亮周围。可以在沙盒选项里关掉。

## 驾驶技能

![piloting](img/piloting_en.jpg)

一项独立的 10 级技能。在角色窗口的“技能”页里，位于 Drones 分类下。鼠标指向某一级可以看到经验值。技能靠使用来增长：不需要书或杂志。

升级带来：

- 10 级时飞行最多快 30%，安装最多快 40%。
- 投掷更准。
- 2 级：可以从手上起飞。
- 3 级：弹道直觉（Trajectory Sense）。

| 获得经验的方式 | 经验值 |
|---|---|
| 用无人机的炸弹炸死一只丧尸 | 10 |
| 炸死一名玩家 | 30 |
| 炸死一只动物 | 4 |
| 制作一个相机 | 10 |
| 制作一套投掷系统 | 8 |
| 某种部件第一次装到无人机的某个位置上 | 3 |
| 每飞行 50 格 | 1 |

警官开局为 1 级，退伍军人为 2 级。

## 多人游戏

![mp_watch](https://images.steamusercontent.com/ugc/12900056839093613829/A667ED3827F70683DB46BA8A93F78EE0A5EAE95F/)

戴眼镜的人都能调到某架无人机的频率观看，只有飞手能操控。

![mp_relay](https://images.steamusercontent.com/ugc/10500193817677393768/6FF4245964B3076DD7D5DA26F58552389E996403/)

放开侦察无人机，拿着遥控器的朋友就能在空中接手。

## 沙盒选项

服务器或世界的主人可以在 **Drones Ukrainian Edition** 页面修改以下所有项目。游戏里的选项名称是英文。

| 游戏内名称 | 作用 | 默认值 |
|---|---|---|
| FPV drone range in tiles | FPV 无人机航程（格） | 130 |
| Scout range in tiles | 侦察无人机航程（格） | 150 |
| Standby: game hours a landed drone waits on a full battery (0 = no drain) | 满电池下降落的无人机能待机的游戏小时数（0 = 不耗电） | 24 |
| Range left with a full load, % | 满载时剩余航程（%） | 50 |
| Extra range per floor of the pilot, % | 飞手每高一层增加的航程（%） | 40 |
| Extra range with the drone 30 m up, % | 无人机在 30 米高处增加的航程（%） | 60 |
| Range lost to every wall or roof on the way, % (0 = walls do not matter) | 途中每面墙或屋顶损失的航程（%，0 = 墙不影响） | 10 |
| Hover time of a Scout on one battery, real minutes | 侦察无人机一块电池的悬停时间（现实分钟） | 6 |
| Extra battery drain with a full load, % | 满载时额外耗电（%） | 100 |
| Extra battery drain at full speed, % | 全速时额外耗电（%） | 150 |
| Zombies hear a low drone, tiles (0: they do not) | 丧尸听到低空无人机的距离（格，0 = 听不到） | 25 |
| You hear the rotors, tiles (0: silent) | 你听到旋翼声的距离（格，0 = 无声） | 90 |
| Wind and rain pushing drones, % (0 = off) | 风雨对无人机的推力（%，0 = 关闭） | 100 |
| Allow payloads | 允许挂载装置 | 开 |
| Spawn equipment in loot | 装备出现在战利品中 | 开 |
| Explosions leave scorch marks | 爆炸留下焦痕 | 开 |
| Explosions break windows | 爆炸震碎窗户 | 开 |
| Explosions bend metal fences | 爆炸炸弯铁栅栏的最大阶段 | 2 |
| Night vision and thermal cameras | 夜视和热成像相机 | 开 |
| Faint light on a flying drone at night | 夜里飞行的无人机带微光 | 开 |
| Piloting skill: experience, levels and their bonuses | 驾驶技能：经验、等级和加成 | 开 |
| Piloting experience, % | 驾驶经验（%） | 100 |
| Flight speed bonus at level 10, % | 10 级时飞行速度加成（%） | 30 |
| Fitting speed bonus at level 10, % | 10 级时安装速度加成（%） | 40 |
| Drop error of a beginner from 15 m, tiles (0: drops never miss) | 新手从 15 米投掷的偏差（格，0 = 从不偏） | 1.2 |
| Part of the drop error gone at level 10, % | 10 级时消除的投掷偏差比例（%） | 100 |
| Trajectory sense (hold aim in flight) | 弹道直觉（飞行中按住瞄准），默认从指定驾驶等级起 | From a piloting level |
| Piloting level for trajectory sense | 获得弹道直觉的驾驶等级 | 3 |
| Slower flight while the trajectory is shown, % | 显示弹道时飞行减速（%） | 35 |
| Piloting XP multiplier (used when the global multiplier is off) | 驾驶经验倍率（全局倍率关闭时使用） | 1.0 |
| Flying drones can be shot down | 飞行中的无人机可被击落 | 开 |
| Zombies claw at low drones | 丧尸会抓低空无人机 | 开 |
| Drone health | 无人机耐久 | 100 |
| Repair: condition one electronics scrap gives back, % | 每份电子废料修复的状况（%） | 35 |
| Damage to a drone from a nearby explosion | 附近爆炸对无人机的伤害 | 100 |
| Chance to pierce a battery, % | 击穿电池的概率（%） | 20 |
| Aim penalty per metre of height | 每升高一米的瞄准惩罚 | 2 |

## 兼容性

- Build 42.23 及以上，需要 ZombieBuddy。
- 多人游戏：本模组不限制玩家人数。已在本地服务器上由两名玩家测试过，大型服务器上尚未测试。夜间相机、爆炸震动和驾驶技能目前只在单人游戏中测试过。
- 可用于现有存档：新战利品出现在你还没打开过的地方。

---

问题和想法请写在 [Steam 页面](https://steamcommunity.com/sharedfiles/filedetails/?id=3861357180)的评论区。模组免费：[在 Ko-fi 支持作者](https://ko-fi.com/panlipton)。

Made in Ukraine by PanLipton 💙💛
