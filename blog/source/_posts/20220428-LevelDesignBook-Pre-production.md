---
title: 20220428 - Level Design Book - BOOK 1. PROCESS - Pre-production
top: false
cover: false
img: https://raw.githubusercontent.com/Medill-East/IMGStorage/master/img/PicGo-Github-PicBed/20220428230803.png
toc: true
mathjax: false
date: 2022-04-28 23:08:46
password:
summary: How to plan a game level with mechanics, experience goals, and pillars
tags: 
  - Game 
  - Game Level Design
categories: Study-Game-LevelDesign

---

## Pre-production

- [原文链接](https://book.leveldesignbook.com/process/preproduction)

- [Level Design Book 随译/笔记](https://medill-east.github.io/2022/04/29/20220428-leveldesignbook-toc/)


> 如何用机制（mechanics），体验目标（experience goals）和支柱（pillars）来规划游戏关卡

### What is pre-production?

> 计划（plans）不那么重要，但是规划这件事本身（planning）很关键。——某个人

**预生产**是项目的早期阶段，在这一阶段你产生想法，并且试图来弄清这个项目到底是干嘛的。这一阶段需要回答一些宏观的设计问题：

- 你在做的是什么
	- 玩家们能在这里干什么（机制，体验目标，节奏（pacing））
	- 哪一部分是最重要的（支柱）
- 你要如何来进行制作
	- 面对同一问题时，别人是怎么解决的（research，调研）
	- 你需要多少时间，这可行吗？（scope，周期）

你对于这些问题的答案在项目推进过程中会发生改变，这没问题。

规划是有用的，但它并不神奇。直到你真的开始动手制作之前，你不会完全理解你所做的东西。

---

### Project planning

“规划一个关卡”具有多种形式。一些人在真正落实到某一个概念前先制作并测试小型的原型，你也可以先写下设计目标以及限制。

为了能实现团队合作的目标，你必须制定计划以及确保不同计划之间有充分的交流，否则你会对其他人失望，项目最终会以失败告终。

但对于一个小型的、单人的、爱好性质的项目，规划没有那么重要。制定一个简单的计划，然后享受整个即兴创作和发现过程中的兴奋与刺激吧。

#### Minimal Checklist

如果你能够回答以下几个基本问题，就足以开始一个小型的单人 jam 项目了：

- [ ] 电梯演讲
	- 在三句话之内，描述项目概念以及什么让这个项目变得有趣
- [ ] 工具
	- 你使用什么引擎或工具？
	- 它们适合于这个项目吗？
	- 从功能性而言，你有什么问题吗？
- [ ] 粗略划定周期
	- 这个项目将花费多长时间
	- 多少个关卡
	- 关卡大小（大关卡还是小关卡）
	- 工作量（大关卡指的是多大的关卡）

#### Recommended checklist

但实际上，除了以上基本问题外，你还应该能够回答以下设计相关问题：

- [ ] 支柱
	- 这个项目最重要的 2-3 个主题/特性是什么
- [ ] 目标体验
	- 你期望玩家们在面对每个关卡时有什么样的反应
	- 或者说期待他们有什么样的情绪或行为
- [ ] 机制
	- 玩家最常经历或使用的活动/交互/技能是什么
- [ ] 资源列表
	- 对于每一个关卡，需要什么样的模型，纹理，音效
	- 已经准备好这些资源了吗，还是需要某人来进行制作

#### Full checklist

对于一个三人以上或是预期三个月以上的项目，还需要进一步回答下列问题：

- [ ] 节奏
	- 在每一个关卡具体发生了什么
	- 为什么会发生这些
	- 关卡之间怎么连接
- [ ] 调研
	- 关卡的设计启发/来源/参考是什么
	- 团队成员之间对于同一件事是否有相同的理解和解释
	- 以更大的文化或者产业视角，如何看待这个项目
- [ ] 世界观架构
	- 这些关卡所在的世界/宇宙是什么样子的
	- 是谁创造了这些地方
	- 什么样的逻辑/情绪指导着关卡建造和使用？（不是很能理解这里的 use 使用的指代，也许指的是游玩？）
	- 详细的周期指定
		- 每一周，甚至更加具体的事件段，应该在做什么
		- 在最终发版前，什么样的特性/关卡是锦上添花，有了更好，但是却可以被砍掉的
		- 这一过程实际非常复杂，一些商业化工作室甚至聘请一个或多个制作人来主要负责周期

### Mechanics

游戏机制指的是在游戏中任何重复出现的活动，系统或策略，基本是玩家经常进行或使用的任何行为。核心机制是一个游戏最常被使用和基础的动作或是系统，而不太频繁的活动可被称为次要机制。

> 何为“机制（mechanic）”有诸多讨论，本书中融合了各家意见。如果想详细了解机制之争，可以[看这里](https://en.wikipedia.org/wiki/Game_mechanics)。

一些讨论游戏机制的例子：
- 超级马里奥 64 的游戏机制由在平台间奔跑跳跃以到达出口的核心机制组成。一些马里奥 64 的关卡也含有通过撞击砖块来触发的隐藏快捷通道等次要机制。
- Doom 的核心机制包括奔跑和射击，几乎没有或者只含有少量的跳跃。有时玩家能够引诱怪物们互相攻击，这是一种被称为内斗（in-fighting）的次要机制。
- 《神偷：暗黑计划 (Thief: The Dark Project)》是一款关于避免直接冲突的潜行游戏，其核心机制是响亮、快速的脚步声会吸引守卫。和马里奥和 Doom 相反，该游戏不鼓励快速移动，奔跑也是一个次要机制。

以上的三款游戏在某种程度上是类似的——都是 3D 动作游戏，都需要在不死亡的前提下到达出口。然而，它们也拥有不同于彼此的规则和游戏机制，而这些其实意味着不同的关卡设计方法。若是使用制作马里奥风格的平台跳跃关卡手法来制作 Doom 关卡可能会让其非常难，而使用制作 Doom 的关卡手法来制作神偷的关卡也会使其难得难以想象。

不要为了这些品类而设计，不要限于熟悉的模式和惯例中。要为了实际存在的游戏而进行设计，感受游戏本身。如果你是在为一个已经存在的游戏来制作 mod，至少先玩这个游戏几个小时，也玩玩其他社区作品。看看 YouTube 上的游玩视频，并注意其他玩家（应该指的是其他 modder？）如何结合不同的机制和游戏系统。

![超级马里奥 64 游戏手册的某一页，其中详细描述了不同的动作和机制](https://raw.githubusercontent.com/Medill-East/IMGStorage/master/img/PicGo-Github-PicBed/20220428131527.png)

#### What if you haven't finalized mechanics yet?

不知道机制时，创建关卡是很难的。机制和关卡互相依存。不在关卡中测试就无法评估机制，而在确立机制前也没办法很好地评估一个关卡。

如果改变机制，你最终会做很多无用功，得到很多基于废弃机制的过时关卡。但如果没有建立足够的测试关卡来衡量机制的潜力，你最终可能会得到一个第一关后就变得无趣的无聊机制。

在游戏开发的整个过程中，你很可能会推翻或者重做关卡。你甚至可能需要重做同一关好几次。没关系，不要将这视作一种无用功，把每一个废弃的版本都视作宝贵的调研。这就是为何我们称之为游戏开发——开发是一个耗费时间的渐进过程。搞清楚什么是一个好的关卡和好的游戏是需要花费时间的。

![大金刚（1981）的早期设计文档，其中展现了机制，控制和玩法流向。取自 Shigeru Miyamoto (from https://twitter.com/forestillusion/status/1443284433268666368/](https://raw.githubusercontent.com/Medill-East/IMGStorage/master/img/PicGo-Github-PicBed/20220428143052.png)

#### Build test maps

作为规划过程的一部分，游戏设计师们经常需要制作简易的可玩地图——一种 blockout 风格的测试地图。这些简陋的关卡只限于开发者内部使用，并且通常不会在最终的公开版本中发布。

从我们的目的而言，这些地图基本不含任何的关卡设计，它们只是大的方形场地，填充着随机的物体和 NPC。

但这并不意味着这些地图没用。这些简单的用于测试的可玩地图对于测试游戏机制、物体表现以及游戏整体感觉是非常中啊哟的。

有关构建用于内部使用的测试地图的更多内容，可以[看这里](https://book.leveldesignbook.com/process/blockout/metrics)。

![在简单的测试地图中测试战神（2018）的战斗原型，来源为 https://80.lv/articles/evolution-of-god-of-war-from-2014-to-2018/](https://raw.githubusercontent.com/Medill-East/IMGStorage/master/img/PicGo-Github-PicBed/GodOfWar2014_CombatPrototype.gif)

### Experience Goals

体验目标指的是让玩家在游玩过程中能够理解或经历的某种想法，感觉，或是活动。为了提出概念性的目标体验，可以试着补充下面的句子：“在这一关中，玩家应该【学会/感到/经历】”

- 在这一关中，玩家应该...
	- 学会如何使用双跳能力（教程体验）
- 在这一关中，玩家应该...
	- 感到脆弱，在到达安全屋后放松下来（情感体验）
- 在这一关中，玩家应该
	- 躲避致命的陷阱并在最后解锁一条捷径。 （活动体验）
- 在这一关中，玩家应该...
	- 感觉就像他们正在逃离中世纪的监狱。 （幻想体验）

#### Advice for setting goals

- 要具体

目标体验不必复杂或深刻，但明确而清晰的体验目标可以帮助你决定要构建的内容以及辨别哪些是不必要的。
比如，“玩家应该玩得高兴”，这是一个模糊的目标，这样的目标无法帮助你进行设计决策。玩家应该体会到什么类型的乐趣？轻松休闲的乐趣，还是一种深度参与的乐趣？
或者说，如果目标是“让玩家感到恐惧”，那么具体指的是什么类型的恐惧？有身体恐惧（body horror），存在恐惧（existential horror），对失败的恐惧，对拒绝的恐惧，中年危机等。

- 从玩家角度思考

体验目标应该避免过度抽象，试着从玩家对其进行思考。理想情况下，当玩家游玩这一关卡时，他们会有怎样的理解，或如何描述他们的感受呢？
比如说，“玩家应该享受非线性（non-linearity）”是一个大多数人难以把握或甚至都不会考虑到的抽象结构。这就不是一个有用的体验目标。这里所指的享受是什么意思，非线性又是什么意思呢？
想象一下在玩家游玩之后进行一场采访，关于这个关卡，你希望他们说些什么呢？如果他们说“感觉，很...非线性...”，你可能会觉得这是种侮辱。

- 定义多重目标

关卡通常都不止有一个体验目标。即使是一个简单直白的教程关卡，也可以从额外设定的某些叙事情节，幻想或情绪体验目标中受益。这些体验目标肯定不如教会玩家如何游玩来得重要，但它们仍然能引导设计决策。
比如，“玩家应该一次性面对五个敌人”是关卡中一个和战斗相关的机制目标。但是有太多的细节还有待确定。一次面对五个敌人应该是一种让玩家感到容易还是困难的体验？这一关卡该被设计在什么地方，是否需要为了可以容纳更多的敌人而设计更大的空间？

让我们尝试为其添加额外的体验设计目标：“玩家应该感到不知所措，但之后发现了一个强化道具”，“玩家应该觉得他们正在保护营地免受丧尸攻击”等等。这样就将足智多谋，防御，生存，和家园的主题引入了进来。营地的概念意味着应该有一个中等大小的户外场地，现在可以就具体的营地类型进行调研（军事营地？徒步旅行营地？冬季营地？），从而让规划更加具体。

### Pillars

贯穿整个项目的最重要的目标体验就是支柱（pillars）——结构性地支撑和证明整个设计的最重要的想法。设定 pillars 可以帮助团队在项目推进过程中有一个共同视野，并且免除那些并不直接服务于主要目标的“冗余”工作。
对于每一个关卡或地区，pillars 是一种帮助你概念化其短期体验目标的设计规划工具。你的关卡的每一个更小的体验目标或是玩法节奏都应该某种程度上服务于你的 pillars，并最终服务于更宏观的游戏体验。
为了便于这些大的设计目标在团队中进行沟通（原文用的 Internalize），用简短的短语或单词来为每个 pillar 命名。比如索尼圣莫尼卡的战神（2018）的内部设计 pillars 是战斗，父/子和探索：

![战神（2018）的核心体验目标/pillars，由 SIE Santa Monica Studio 呈现](https://raw.githubusercontent.com/Medill-East/IMGStorage/master/img/PicGo-Github-PicBed/20220428221919.png)

因为这是一个具有高额预算的 3A 游戏，他们的体验目标也包括了像是“高光学【动作捕捉】保真度”这样的生产价值目标。
你可能在想，这个和角色动画有关的目标与关卡设计关系不大，但想想一个让动捕角色动画看起来很糟的关卡——谁应该对此负责来改变工作呢，关卡设计师还是动画师？
因为整个团第都已经同意将动捕动画作为具有高优先级的 pillar，这样的实现公示意味着关卡设计师也应该调增关卡以适应已有的动画。
如此，pillars 能够帮助我们来定义什么才是对整个项目而言重要的东西，从而使得整个开发过程中能够做出更加一致和连贯的决策。

---

### Example: "Mask of the Rose"

Mask of the Rose 是一个由 Failbetter Games 制作的 2D 视觉小说/基于选择的叙事游戏。尽管它并不是一个具有 3D 关卡的射击游戏，它也有一些相似的 pre-production 需求：

> “在 Failbetter，当我们从预生产全面投入生产中时，游戏必须有一个合理紧凑的设定好的周期，必须建立用于生产不同类型内容的管线，并且有关游戏本质的问题都有相应的答案。
> 什么样的问题？在 Mask of the Rose 项目中，它们包括：
> 将使用什么引擎和中间件来制作游戏？
> 制作管线是什么样的，它是自动化的吗？
> 游戏中会有哪些【玩法系统】？是否已经对这些系统进行了充分的原型设计？
> 在游戏中会出现多少个角色？制作角色的美术流程是什么？玩家如何自定义主角？”
> —— Stuart Young, ["Leaving Pre-Production on Mask of the Rose"](https://www.failbettergames.com/news/leaving-pre-production-on-mask-of-the-rose), 16 August 2021

### Example: Dishonored 2, "Clockwork Mansion"

Dishonored 是一个有关探索复杂地区的 3A 品质第一人称潜行动作 RPG 游戏系列。在 耻辱 2 中，有一个“发条大厦”关卡，其中的关卡结构会动态变化。

Arkane Studios 设计师 Dana Nightingale 构建了一个概念验证预生产原型：（原文括号中为 Twitter thread，不是很理解这里所代表的含义）

> “我在 2013 年初，早在该地图被获准加入游戏中之前就创立了这个概念验证原型。当时的想法介于“它好棒”和“我还是应该继续打磨”之间。确实如此，但在地图正式确定之前，仍有超过一年的时间。
> 但可以肯定的是，我能够让一堆方块移动变形为我想要的样子。如果使用真实几何来做是不可能的，这也是我制作这个原型的原因。
> 这个原型引入了房间的概念，这些房间像货物集装箱一样移动和嵌入不同地方，让整个地图的布局完全动态，并且没有使房间产生形变。很高兴我们没有走让房间形变的那个方向。
> ...
> 在对其他原型进行了将近一年的工作后，是时候重新审视这一关卡并最终对其进行验证了。我做了一个新的版本，其中曲折的房间更少了，但是更加强调“场景背后”的区域。”
> —— [Dana Nightingale (@DanaENight), 14 October 2021](https://twitter.com/DanaENight/status/1448582302855045124)

这个关卡在预生产阶段花费了 7 个月，在大约 18 个月后被纳入了最终的版本中。

<iframe width="560" height="315" src="https://www.youtube.com/embed/-BgynKsHKUo" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>

---

### To review...

- 机制是游戏中的重复系统和重复交互
	- 核心机制是出现频率最高的，次要机制偶尔会丰富更有经验的玩家的游戏体验
- 体验目标是整个关卡与玩家有关的设计目标
- Pillars 是整个游戏的主要设计目标。想让玩家从中学习、感受或理解什么？
- 多大程度上需要预生产的规划？这需要具体情况具体分析：
	- 小型的随意项目可以几乎不需要规划
		- 大型的长期项目可能需要一个大型的的内部 wiki
		- 对于从来没有一起合作过的团队，预生产的规划可以帮助合作者们相互协调和信任
- 规划可以帮助你，但不要让其限制你。一旦已经进入项目中，根据需要来改变或者重新制定计划。

### Now what?

-   Pre-production in more detail:
    
    -   [**Research**](https://medill-east.github.io/2022/04/30/20220430-leveldesignbook-pre-production-research/) is vital for projects focusing on story or realism.
        
    -   Single player projects require special attention to [**pacing**](https://medill-east.github.io/2022/04/29/20220429-leveldesignbook-pre-production-pacing/).
        
    -   Projects often start too big and must be [**scoped**](https://medill-east.github.io/2022/05/02/20220502-leveldesignbook-pre-production-scope/) down.
        
    -   Big narrative projects benefit from [**worldbuilding**](https://medill-east.github.io/2022/05/01/20220501-leveldesignbook-pre-production-worldbuilding/).
        
    
-   Or you might move on to the [**layout**](https://book.leveldesignbook.com/process/layout) phase of level design.
    

### Further reading and resources

-   [**"A Series of First Steps - Overcoming the Digital Blank Page"** by Seth Marinello](https://www.youtube.com/watch?v=R75g3elj7y4) (GDC 2014)
    
-   [**"An Approach to Holistic Level Design"** by Steve Lee](https://www.youtube.com/watch?v=CpOoTAVeEcU) (GDC 2017)
    
-   [**"Finding Duskers: Innovation Through Better Design Pillars"** by Tim Keenan](https://www.youtube.com/watch?v=kzQDVtysXjA) (GDC 2017)
    
-   [**"A Playful Production Process"**](https://www.playfulproductionprocess.com) (2021) by Richard Lemarchand is an approachable textbook that introduces game production methods, ideal for late high school / university students.
    
-   [Pre-production (Wikipedia)](https://en.wikipedia.org/wiki/Pre-production) is a formalized process for film and music industries.

---

## Backlink

- [Level Design Book 随译/笔记](https://medill-east.github.io/2022/04/29/20220428-leveldesignbook-toc/)