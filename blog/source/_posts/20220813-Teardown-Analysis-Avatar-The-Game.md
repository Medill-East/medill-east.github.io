---
title: Avatar：The Game 拆解分析
top: false
cover: false
img: https://raw.githubusercontent.com/Medill-East/IMGStorage/master/img/PicGo-Github-PicBed/20220803181126.png
toc: true
mathjax: false
date: 2022-08-13 21:42:19
password:
summary: 这是一份由我写于 2022 年 8 月对游戏《Avatar：The Game》的 Teardown Analysis。
tags: 
  - Game 
categories: Study-Game-Analysis

---

## 《 Avatar: The Game》 Teardown Analysis

### 写在最前面

本拆解分析基于 PC 版进行，我自己只玩了 Na'vi 的主线，会结合网上的[通关视频](https://www.youtube.com/watch?v=RTLYtoWCdTM&t=16982s) 进行 PC 版人类主线的分析。

### 游戏概况

- 开发公司：Ubisoft
- 上线时间：2009 年 12 月 1 日
- 类型：FPS + RPG
- 特色：
	- 双主线分支
	- 多种可驾驶载具
	- 可选的 3D 显示效果
- 商业表现（翻译自 [Wiki](https://en.wikipedia.org/wiki/Avatar:_The_Game)  页面）
	- 该游戏的销售起步缓慢，但最终在所有平台上销售 270 万台，超出预期。Ubisoft 首席执行官 Yves Guillemot 称该游戏是“对公司的积极贡献”，理由是这部电影的成功及其在 DVD 上的推出带来了销售额的增长。
- 简介
	- 据 [Wiki](https://en.wikipedia.org/wiki/Avatar:_The_Game) 页面上的信息显示，该游戏的故事设定在同名电影事件的前两年，即设定为电影的前传。（但其实玩下来感觉是平行世界设定的感觉）
	- 考虑到其发售时期（12 月 1 日）是定在了电影上映前两周左右，若是假设该游戏最开始就是电影“造势”的一部分，那么可以假定该游戏要达成的核心目标之一是世界观的展现以及吸引玩家后续也成为电影的观众。
	- 整体游玩过后，游戏确实也主要围绕叙事展开，故后续分析也会基于“该游戏的设计核心是叙事”这一前提进行。

### 游戏截图展示

<img src="https://raw.githubusercontent.com/Medill-East/IMGStorage/master/img/PicGo-Github-PicBed/James Cameron's AVATAR™_ THE GAME 2022_8_2 6_39_44.png" style="zoom: 50%;" />

<img src="https://raw.githubusercontent.com/Medill-East/IMGStorage/master/img/PicGo-Github-PicBed/James Cameron's AVATAR™_ THE GAME 2022_8_3 5_11_57.png" style="zoom: 50%;" />

### Core Loop 展示

![CoreLoop](https://raw.githubusercontent.com/Medill-East/IMGStorage/master/img/PicGo-Github-PicBed/202208080028AvatarCoreLoop.jpeg)

可以看到，《Avatar：The Game》（以下简称为 Avatar）中的玩家目标其实较为清晰，即通过不断完成任务来解锁新剧情、新玩法，以及不断让角色变强。但其实后两者最终都会服务于新剧情的解锁这一目标。

### 机制相关（主要以 Na'vi 支线为例）

#### 养成

从 Coreloop 中可以看到，本作中的资源类型其实很少，能够称得上养成相关的资源只有经验值（XP）和策略点（Credits）。

##### 展示

- XP

其中 XP 的来源主要是任务，任务奖励通常为 6000 XP，后期会提升到 8000 XP。杀敌能获得的其实较少，并且杀敌获得的 XP 量基本是固定的。以 Na'vi 支线为例，击杀人类士兵， XP 通常为 50，击杀驾驶 AMP 的人类士兵，XP 通常为 150。印象中击杀所获取的 XP 量到了很后期有一次下调 （50 -> 30，150 有没有下调有些记不清了），但基本可以说是全程不变的。

而 XP 积攒到一定量后就可以升级解锁新的装备/技能/武器了。

- Credits

Credits 机制算是本作中值得一提的养成小机制。Credits 可以视作 XP 的一种等值获取物，每当获取了 XP 之后，相当于也自动获取了等量的 Credits。

Credits 的使用依托于各传送点。本作中的各个传送点处除了可以进行传送，还内置了 Conquest 小游戏，可以将其视为一个简单的回合制 SLG 。玩家可以通过使用 Credits 来换取相应的单位，以下部分译自 [Fandom 页面](https://james-camerons-avatar.fandom.com/wiki/Conquest_(Mini_Game)) ：

> 单位分为三类：
> 1）步兵（RDA 步兵和 Na'vi 战士）；
> 2）重型步兵（AMP 套装和 Thanators）；
> 3）空中单位（Samsons 和 banshees）。
> 
> 在回合开始时，玩家可以购买升级并随心所欲地移动他们的部队。
> 
> 小游戏中的星球被分成许多领土，每个领土都有自己的驻军，需要击败才能占领它。玩家决定他们希望投入多少单位进行战斗。战斗结果会自动计算。
> 
> 单位先攻击对应的职业：例如，如果敌方有女妖，参孙总是会攻击女妖。攻击替代职业的单位会受到惩罚，因此建议仅使用相同类型进行攻击。在回合结束时，玩家需要至少剩下 500 名士兵才能征服领土。
> 
> 对方也可能在他们的回合中进攻，因此在边界附近维持驻军很重要。

<img src="https://raw.githubusercontent.com/Medill-East/IMGStorage/master/img/PicGo-Github-PicBed/James Cameron's AVATAR™_ THE GAME 2022_8_13 23_25_56.png" alt = "Conquest" style="zoom: 50%;" />

玩家通过在 Conquest 中占领土地可以获取主世界中多种属性的提升（即 coreloop 中的 Conquer Reward）：

- Critical Chance
- Range
- Health
- Armor
- Troops
- XP

##### 感受

- 是服务于叙事核心的简单养成体系

还是回归最开始所假设的“以叙事为主”的核心目标，那么这样稍显简单的养成体系也就说得通了。我个人的游玩经验表明，在不利用 Conquest 机制所带来的属性提升的情况下也能顺畅地通关，所以说 Conquest 机制在我看来属于一种 pacing 调节手段，并不属于核心养成机制。

- 可改进的点 1：养成路线是单一的

特定 XP 能获取的奖励是固定的，甚至可以在特定菜单中提前预览，这样其实在很大程度上降低了玩家的期待感。

改进方式也容易想到，比如隐藏本可以被预览的奖励，以及构建商店体系和技能树体系，但后者可能会与叙事推进的核心目标有些许冲突。也许现有的这种以 “无需思考的养成路线 + 可供选择的辅助养成机制” 就是多方权衡后，可服务于叙事核心的较好方式。

#### 坐骑 - Mount

##### 展示

- Direhorse

即最常见也最常用的夜魇马，骑上之后是无法进行攻击的，但可以按键让其进入速跑模式。

<img src="https://raw.githubusercontent.com/Medill-East/IMGStorage/master/img/PicGo-Github-PicBed/James Cameron's AVATAR™_ THE GAME 2022_8_13 20_14_13.png" alt = "Direhorse" style="zoom: 50%;" />

- Mountain Banshee

即 Na'vi 的主要飞行坐骑，主要在游戏前中期可以使用，也有几个涉及需要驾驶 Banshee 完成的任务，但在游戏中后期基本不再有需要专门驾驶 Banshee 的任务，我个人的任务线中也并未发现需要，甚至是可以骑乘 Banshee 的点。因为在传送点附近一般都只有夜魇马，不会有 Banshee 可供骑乘。

<img src="https://raw.githubusercontent.com/Medill-East/IMGStorage/master/img/PicGo-Github-PicBed/James Cameron's AVATAR™_ THE GAME 2022_8_13 20_15_56.png" alt = "Banshee" style="zoom: 50%;" />

- Thanator

这是在中后期部分特殊任务中可供骑乘的强力坐骑，应该也是 Na'vi 支线中唯一在骑乘后依然可以攻击的坐骑。按键可以命令 Thanator 进行攻击，且攻击较高。

<img src="https://raw.githubusercontent.com/Medill-East/IMGStorage/master/img/PicGo-Github-PicBed/James Cameron's AVATAR™_ THE GAME 2022_8_3 4_35_20.png" alt = "Thanator" style="zoom: 50%;" />

- Great Leonopteryx

其实就是影片中会出现的 Last Shadow，只在最终前往灵魂之井的路上可被骑乘（也就是只能骑一次，一小会儿）。

<img src="https://raw.githubusercontent.com/Medill-East/IMGStorage/master/img/PicGo-Github-PicBed/James Cameron's AVATAR™_ THE GAME 2022_8_3 7_38_08.png" alt = "Great Leonopteryx" style="zoom: 50%;" />

##### 感受

整体而言，坐骑的解锁是随着任务推进自然展开的，没有什么特殊条件。

- 可改进的点 1：剧情 bug

Great Leonopteryx 部分也是我为什么说感觉玩下来之后觉得本作虽然设定是电影时间线的前两年，但却给我一种平行世界的感觉。因为影片中说 Rider of Last Shadow 已经多年未再出现，但明明在本作中我们已经成为了 Rider of Last Shadow。

- 可改进的点 2：坐骑的驯服过程不如影片中激动人心

让我稍感失望的是，我本以为驯服 Banshee 会引入类似 QTE 等交互机制才能完成，没想到直接是以剧情动画形式呈现的。包括最后部分骑上 Great Leonopteryx 也是，直接以剧情形式引入了，这使得这两个在片中很有象征意义的伟大时刻在本作中显得稍微有些平淡。

问题是由于没有驯服成本导致的，让玩家觉得获取得过于轻松。所以改进方案也可以从此着手，以如增加 QTE 驯服等机制来增加驯服成本（当然了，同类坐骑只需要在最开始的时候驯服一次）。这当然也会导致开发成本上升，所以有可能目前的呈现是各方妥协之后的结果。

#### 武器 - Weapons

##### 列举

<img src="https://raw.githubusercontent.com/Medill-East/IMGStorage/master/img/PicGo-Github-PicBed/James Cameron's AVATAR™_ THE GAME 2022_8_13 20_53_12.png" alt = "Weapons" style="zoom: 50%;" />

<img src="https://raw.githubusercontent.com/Medill-East/IMGStorage/master/img/PicGo-Github-PicBed/20220813170441.png" alt = "Weapons Detail" style="zoom: 50%;" />

##### 感受

除去最上方的不可替换的弓武器，有三个武器槽可供替换。

- 可改进的点：单次攻击判定使得战斗节奏不够流畅

	-  1）以近战武器为例，本作中使用了单次攻击进行判定，即单次按键只能触发单次攻击，是否能攻击成功与当前的攻击方向以及武器攻击范围有关。
	- 2）一共有两套攻击动作，但效果是相同的。
	- 3）因为攻击动画是强制播放的，所以会出现若是当前攻击没有打对方向，就需要等攻击动画结束了重新发动攻击，在此期间看着敌人干着急的情况，使得战斗没有那么流畅。
	- 4）在按下按键后改变攻击方向是无效的，也就是说如果你一开始攻击时方向有误，即使在攻击过程中调整了攻击路径也是无用的。

以上几点最终导致了近身作战的体验没有那么顺畅。

针对以上几点其实可以分别提出改进方案，这里只提出对于 4）的改进方案：即在攻击过程中保持攻击判定有效，即若是开始时攻击方向有误，按下攻击键后的攻击过程中若是成功调整了攻击路径，则判定攻击依然有效。如此就可大大减少战斗过程中的 “割裂感”。

- 可改进的点：战斗深度较浅

这个部分其实主要指的是近身战斗的武器战斗动画，也和敌人和武器的数值设计有关。

如上面 2）所说，本作中各武器的战斗动画其实较为简单，且动作间区分度不大。5 次连击后所引入的怒气攻击倒是提升了战斗深度（可操作性）。

此外，武器的属性数值以及敌人的生命设计也和战斗深度相关。各武器拥有不同的攻击（Attack）、攻击速率（Rate of Attack）和攻击范围（Range），但从游玩体验而言，Attack 的数值提升对于战斗体验的影响几乎没有？

无论是前期还是后期，感觉近战时普通士兵都是几刀一个，然后 AMP 都是需要连击接怒气攻击就可以击杀。前后期没有明显不同的战斗体验。

远程一般使用弓箭攻击，因为 crossbow 的弹药量实在太少。对于普通士兵，只要弓箭蓄力满，并且射击角度合适（我游玩时是用的手柄，所以还开了瞄准辅助），基本能做到一箭一个，这个倒是很爽快。不过远程武器很难对 AMP 这种皮糙肉厚的敌人造成有效杀伤，所以还是需要转为近战。

虽然对战斗系统的了解不多，但还是尝试着对该问题提出改进方案。

既然假定问题出现在 1）武器的战斗动画以及 2）数值设计。那么解决方案也便针对问题提出。个人感觉需要优先解决问题 2），即提供有梯度的敌人难度，同时辅以相应的武器成长（可能不仅是数值层面，特殊属性的增加可以极大提升玩家对于武器“力量感”的感知），这样能使得战斗更富于变化。

当然了，与此同时增添更多样化的武器战斗交互也能很好提升战斗深度，但在考虑叙事核心的前提下，这部分被作为 “锦上添花” 的部分被暂时砍掉也很合理。

- Club & Axe 和 Fighting Staff 类武器区分度有限

这两类大概可以称之为棒类和杖类武器，实际使用中感觉区分度很有限，即两类武器用起来没什么区别，无论是伤害，攻击速率和攻击范围，都区别不大，唯一的区别应该是样式？

改进方案：同样的，可以采取前面所提到的，可以为不同类型的武器增添独特的攻击特效和效果，从而提升区分度。如使用棒类武器有几率造成眩晕，如使用杖类武器有可能造成击退等。

#### 套装 - Armor

##### 展示

<img src="https://raw.githubusercontent.com/Medill-East/IMGStorage/master/img/PicGo-Github-PicBed/James Cameron's AVATAR™_ THE GAME 2022_8_13 20_58_16.png" alt = "Armor" style="zoom: 50%;" />

##### 感受

套装也是随着游戏进程不断解锁的。

- 后期套装缺少区分度

套装的三项数值 Protection，Vitality 和 Mobility 基本随着所获取套装等级的提升也逐步提升，但是后期所获得的 IV 级套装除了样式上的差别，在数值上的区分其实并不太大。

改进方式也和武器的改进思路类似，可以考虑为不同套装增加特殊属性，比如对某些技能具有强化效果，如此便可以较低的代价大大提升套装之间的区分度，

#### 技能 - Skills

##### 展示

![](https://raw.githubusercontent.com/Medill-East/IMGStorage/master/img/PicGo-Github-PicBed/20220813164807.png)

##### 感受

无论是 Na'vi 还是 人类，都是四个技能槽，后面的技能感受主要以  Na'vi 为例。

如图所示，技能类别大概可以分为攻击型，防御型（包括了治疗），BUFF 型，以及召唤型。

- 做得好的点：技能定位差异做得好，可选多种搭配方案

各个技能的定位其实都不太一样，所以这个部分其实提供了较高的玩法自由度，玩家可以根据自己的喜好来搭配技能。但治疗技能还是可以算必备技能。

### 故事线展示

![](https://raw.githubusercontent.com/Medill-East/IMGStorage/master/img/PicGo-Github-PicBed/202208122310avatarstoryline.jpeg)

游戏最开始时玩家可以选择与性别绑定的形象。但无论选择如何，玩家在游戏中的角色都被称之为 Ryder。

简言之，开始阶段的故事围绕寻找潜伏在人类阵营中的“间谍”展开，找到后需要选择阵营。

若选择了人类阵营，则在上一阶段所操控的 avatar 会被剧情杀，从而只留有了人类之身。而后需要收集 unobtanium shards，获得 harmonics 从而找到 dormant Well of Souls。这可以帮助人类来切断纳美人与其祖先树的联系。在任务进行过程中，主角发现原来的指挥官 Falco 叛变了，他抢走了用于控制 Eywa （纳美人的蜂巢思想集群） 的模拟器，并带着模拟器自己前往了灵魂之井。玩家在前往灵魂之井地区，并帮助肃清了这个地区之后会与 Falco 当面对峙。Falco 无视玩家所说的 “要是胡乱启动模拟器，会使得这个星球上的所有生物都死去”，从而逼迫玩家杀死了 Falco。玩家自己启动了模拟器，切断了纳美人和祖先树的联系，使得人类阵营赢得了战争的胜利。但之后被告知 Eywa 在谋划些什么，也会有更多人类到来。游戏结束。

若选择了纳美人阵营，会被带到营地，然后原来的身体也会被设法运送到营地中，但在一次战斗中，人类身体仓被破坏，纳美萨满帮忙进行了意识转移，而后便成为了纳美人。之后是与人类分支对应的任务，即收集 shards，获得 harmonics，寻找 Well of Souls。在收集 shards 过程中，部分 shards 被毁，使得玩家在缺失 shards 的情况下 “不得不自己尝试激活” willow tree 并且成功了，这也使得纳美萨满认定玩家就是 the First Voice，是能与 Eywa 对话的传说纳美人。之后玩家前往灵魂之井地区，帮助 3 位纳美领导人守卫了该地区，并骑上了 a great leonopteryx 前往了灵魂之井，最终激活灵魂树，灵魂树释放了类似电磁脉冲的攻击，击落了人类飞机。玩家与纳美领导人于灵魂之树前相遇，并说更多人类将会到来。游戏结束。

我个人是花了差不多 8 小时单通了纳美人的直线（我也不知道为什么花了这么久...），但网上的通关演示差不多是分别花了 4 小时 40 分和 3 小时 40 分左右通关了纳美人和人类支线。可以说纳美人的支线比起人类支线会稍长一些。

### 核心目标相关分析 - 叙事

因为我并没有系统学习过有关游戏叙事设计的相关方法论，所以以下分析更多会基于个人主观看法，可能多有不足，欢迎批评指正。

还是回到最开始所提到的本作的核心目标——作为电影正式上映前的“开胃菜”，需要很好地展现世界观，以及吸引玩家后续也成为电影的观众。

#### 本作展现了什么样的世界观

该部分分析参考了以下文章：
- [设计一个好的游戏世界观需要哪些必备要素？ ](https://www.sohu.com/a/23171411_204728)

##### 世界背景

即这是一个怎样的世界？

- 时间：2152 年（电影中的时间线的两年前）

- 地点：南门二恒星系生态茂盛的潘多拉（Pandora）卫星

- 事件（部分译自 [Fandom 页面](https://james-camerons-avatar.fandom.com/wiki/James_Cameron%27s_Avatar:_The_Game) 及电影的 [wiki 页面](https://zh.m.wikipedia.org/zh/%E9%98%BF%E5%87%A1%E8%BE%BE)）：

背景是扩张主义与生物多样性的对抗。

玩家扮演 Lance Corporal Able Ryder 的角色，他是一名来到遥远世界 Pandora 的 SecOps 信号专家，因为与 Avatar（人类 DNA 和潘多拉本土物种 Na'vi 的混合体）的基因型适配，所以从百万人中被挑选出来参加 Avatar Program。 莱德学会了驾驶自己的化身（Avatar）。 随着莱德进一步冒险进入潘多拉丛林，他更多地了解了潘多拉的许多生物，纳美人，以及他们为拯救潘多拉而与公司进行的斗争。 在这场冲突的爆发点上，莱德必须决定他真正效忠的地方：要么是 RDA，要么是纳美人。

- 核心地点：

人类阵营貌似没有所谓核心地点的设定，更多的是类似据点之类的地方。

而纳美人除了各个部落的子据点，还有所有纳美人的核心据点（home tree），也有本作中人类方要攻击的，用于纳美人与先祖沟通的灵魂之井（Well of Souls）

##### 人物设定

- 阵营：开采矿物和殖民的人类 vs. 要保护本地生态的土著纳美人

人类自不必说，但是纳美人是与人类完全不同的种族，为此，纳美人的相貌（蓝色皮肤的瘦高种族），语言及文字（纳美语），生活习性（原始部族）都是经过精心设计的。

>> 据电影的 [wiki 页面](https://zh.m.wikipedia.org/zh/%E9%98%BF%E5%87%A1%E8%BE%BE) 上的说明，纳美人相貌的灵感来自于卡梅隆母亲很早以前做的梦中出现的身高 12 英尺的蓝肤女人。
>> 虽然游戏中并没有语音旁白，但其中已经展现了奇特的纳美语文字。
>> ![](https://raw.githubusercontent.com/Medill-East/IMGStorage/master/img/PicGo-Github-PicBed/20220813010325.png)

其实人类阵营内还可以细分为 “希望尽可能保护纳美人利益” 的子阵营，但这部分会放在下面的势力设定阐述。

- 势力设定：

人类阵营中大致可以分为四支势力：1） 开矿公司势力；2）公司所聘请的军方势力；3）服务于公司的人类科学家势力；4）偏向保护纳美人的人类势力。

人类阵营中的所有势力明面上都是服务于开矿公司的，但貌似在游戏中玩家基本都是接受来自军方的任务。

纳美人阵营中也包含 1）主战派和 2）主和派。纳美人以部落形式散落在整个星球上的不同地方，但也有核心区域（home tree）。

- NPC 设定（译自  [Fandom 页面](https://james-camerons-avatar.fandom.com/wiki/James_Cameron%27s_Avatar:_The_Game)）：

	- 人类
		- Able Ryder，一个从地球带来的 RDA 咕噜加入阿凡达计划，并在潘多拉寻找一个圣地。他或她是游戏的主角。
		- Falco 指挥官是一名海军军官，也是 RDA 的安全负责人。他认为 Na'vi 只不过是对 Pandora 采矿作业的威胁，如果要实现 RDA 目标，就必须消除这种威胁。即使玩家与 RDA 结盟，他也是游戏的主要对手。
		- Kendra Midori，是 RDA 的主要联系人。她相信 RDA 的事业，并且不情愿地理解 Na'vi 和 RDA 之间的战争可能是不可避免的。如果莱德站在 RDA 一边，她也会对莱德有浪漫（如果玩家是男性）的感觉。
		- Victor Monroe 是一位尊重莱德但对法尔科感到不自在的科学家。
		- René Harper 博士是 RDA Avatar Program 的负责人。在潘多拉的所有岁月里，哈珀与许多纳美人建立了密切的联系。他了解他们的生活方式，并且看到了 RDA 采矿作业的破坏性。他很快就变成了纳美人的内奸，并试图说服玩家加入他们。
		- 格蕾丝·奥古斯丁（Grace Augustine）是游戏中第一个出现的人。格蕾丝是阿凡达计划的一部分。她将莱德分配给哈珀博士，并且在整个游戏中只出现了 3 次——她的第一次出现是在游戏开始时，第二次是在选择了 RDA 的一方之后，当人们可以从地狱之门控制室听到她的信息时，如果站在 RDA 一边，最后一个在比赛的最后。
		- Trudy Chacon，在为 RDA 战斗时，在游戏的大部分时间里都是您的私人直升机飞行员。
		- Colonel Quaritch，是类似于电影的指挥官。他只在游戏快结束时出现（如果玩家站在 RDA 一边），接替 Falco 指挥官。他最终继续带领 SecOps 部队取得最终胜利，前提是玩家仍然与 RDA 结盟。
		- Winslow 是该领域的非裔澳大利亚 SecOps 指挥官。
		- Batista,，是 RDA 的精英炸药专家。尽管他经验丰富，但他对莱德的态度几乎是自大和悠闲的。

	- 纳美人
		- Amanti，是 Torukä Na'rìng 的 Tipani 氏族的领袖。虽然性格平和，但她一直对 RDA 保持警惕，因为他们在氏族狩猎场的中心建造了一座大型建筑群。
		- Beyda'amo 是一名纳威战士，他认为与 RDA 没有和平的余地。他认为人类必须被淘汰——就这么简单，并怀疑莱德的才能，但在比赛接近尾声时开始尊重他。
		- Tan Jala 是一位希望与 RDA 和平相处的纳威战士。他相信张开手掌而不是拳头的对话，并与 Able Ryder 交朋友。
		- Marali 是 Bayda'amo 的伴侣，她和他一样相信 RDA 的存在对 Pandora 及其居民构成了真正的危险，但与她的伴侣不同的是，她并不讨厌人类，而且似乎信任 Ryder。
		- Swawta，是一位年轻的纳威战士，如果他加入纳威派系，他会与 Able Ryder 成为朋友。
		- Tsahìk Sänume，是蒂帕尼氏族的女族长。她相信 Able Ryder 可以帮助 Na'vi 阻止 RDA 的袭击。

简言之，若是选择人类阵营，玩家体会到的可能是一种根据指示完成特定区域占领和推进扩张工作的感觉，所以接触的大多 NPC 都是指挥官或是合作的同事设定；若是选择纳美人阵营，则是会经历需要获取信任的阶段，所以有设定相应的 “刺头” NPC（Beyda'amo），其他基本都是主和派的纳美人，不会表现出与 Beyda'amo 相同的不信任。

##### 力量体系

人类的力量来自于机械，除了一些大型飞行器和机械，还有类似高级外骨骼的机甲装备 AMP。这部分其实都比较好理解，也易于接受。

![AMP](https://raw.githubusercontent.com/Medill-East/IMGStorage/master/img/PicGo-Github-PicBed/20220813005154.png)

而纳美人的力量则是在游玩过程中才逐渐揭晓的，它们可以通过神秘力量与潘多拉星球上的其他生物建立联系，甚至存在类似蜂巢思维的思维集合体 Eywa。并且主要使用刀杖弓弩等武器作为攻击方式。

这样一来，一个 “现代机械化人类军团 vs. 古老神秘力量原始部族” 的力量冲突背景就被描绘出来。

##### 主线故事

这里在前面故事线展示部分已经描述过，不再展开。
简言之，玩家的阵营选择决定了主线展开是 “帮助人类阵营进行扩张，击退纳美人” 还是 “帮助纳美人保护星球，击退人类” 。直观清晰。

#### 本作是否实现了假定的展现世界观及吸引玩家成为观众的核心目标

本作清楚展现了在潘多拉星球开采资源的人类与希望保护本地生态的土著部落之间的利益冲突，也很好地展现了 “现代机械化人类军团 vs. 古老神秘力量原始部族” 的力量冲突。此外，在视觉层面展现很好地展现了奇妙的潘多拉星球（据  [wiki 页面](https://zh.m.wikipedia.org/zh/%E9%98%BF%E5%87%A1%E8%BE%BE) 显示，潘多拉星球的地形地貌设定参考了张家界，令人欣喜），游戏中的 PANDORA-PEDIA 也为玩家提供了详实的图文资料以便玩家了解相应世界观设定。

<img src="https://raw.githubusercontent.com/Medill-East/IMGStorage/master/img/PicGo-Github-PicBed/James Cameron's AVATAR™_ THE GAME 2022_8_13 20_18_36.png" alt = "PANDORA-PEDIA" style="zoom: 50%;" />

抛开前面所提到的关于 Rider of Last Shadow 的剧情相关 Bug 外，本作中展现出的世界观和电影中的世界观几乎是一一对应的，所以玩家在游玩后观影时不会感觉有世界观不一致的问题。

个人认为本作很好地实现了假定的展现世界观以及吸引玩家成为观众的核心目标，此外甚至也吸引了观众反过来成为玩家。这一点可以从其最终超出预期的市场表现看出。

### 值得一提

这里主要会提及一些在游玩过程中感觉让我印象深刻的点。

- 让人印象深刻的纳美语

剧情中有个部分提到了要去攻破人类的 sky tower，然后我们的主角说那里有爆炸性的盒子，然后就提到了纳美语对应 boom boom 的单词是 kxangangang，当时听到这个单词的发音确实觉得很有喜感。

这些考究的纳美语也很好地提升了玩家代入感，使玩家感到纳美人也是真实存在的！

![Boom Boom - kxangangang](https://raw.githubusercontent.com/Medill-East/IMGStorage/master/img/PicGo-Github-PicBed/boomboom.jpg)

- 孙子兵法

在后期的一个任务中，纳美人采取了类似声东击西分散力量的战略，并提到了这是学习自孙子的书，那自然就是孙子兵法了。看到这里的时候还挺惊喜的哈哈。

![Sun Tzu](https://raw.githubusercontent.com/Medill-East/IMGStorage/master/img/PicGo-Github-PicBed/20220813194246.png)

- 缺少激动人心的 BOSS 战斗

整体游玩之后感觉在一些关键节点，如坐骑的获取（特别是骑 Great Leonopteryx）等部分做的简化较多，可能会导致玩家对一些关键事件的印象不够深刻。

### 总结

总的来说，本作以较简化的养成机制服务于核心的叙事机制，为玩家们提前展现了奇妙的潘多拉世界，并最终赢得了还不错的市场表现。

综上，本文借助 Teardown Analysis 方法对游戏《Avatar: The Game》进行了分析。

感谢您的阅读，欢迎大家批评指正！
