---
title: 20220506 - Level Design Book - BOOK 1. PROCESS - Combat - Balance
top: false
cover: false
img: https://raw.githubusercontent.com/Medill-East/IMGStorage/master/img/PicGo-Github-PicBed/20220506234428.png
toc: true
mathjax: false
date: 2022-05-06 23:42:46
password:
summary: The player's options throughout the level, the fairness of where the player can go
tags: 
  - Game 
  - Game Level Design
categories: Study-Game-LevelDesign

---


## Balance

- [原文链接](https://book.leveldesignbook.com/process/combat/balance)

- [Level Design Book 随译/笔记](https://medill-east.github.io/2022/04/29/20220428-leveldesignbook-toc/)


> 玩家在整个关卡中能做的选择，玩家可以去哪里的公平性

---

### Why balance a level

地图平衡是贯穿整个关卡的真实的以及玩家可感知的公平性。玩家是会怪自己没有理解怎么利用关卡，还是会怪关卡设计师把他们置于绝境呢？

一个平衡良好的关卡支持多种玩法风格，也会让玩家保持对于结果的投入（保持期待与热情），平衡不佳的地图可能会促使玩家因为沮丧或挫败而退出游戏。

尽管可以说平衡适用于任何关卡，但平衡对于基于战斗的关卡和竞技性的多人地图而言最为重要。

#### Single player has no balance

对于对抗 AI 的游戏而言，“平衡”其实没什么意义。几乎所有合作性的“Player vs. Enemy” （PVE）或是单人游戏都会故意不平衡以利于玩家。

敌人 AI 会故意占据有明显弱点的位置，因为这些情况下的游戏是基于完成的目标而设计的。此时，一个“公平”的关卡为玩家提供了充足信息和机会来取胜。AI 对手的目标是以一种有趣的方式输掉。从本质上讲，我们必须以玩家喜好来操纵游戏，并为玩家提供令人信服的机会来进一步操纵游戏。

所以当我们谈论地图平衡时，所指的是多人地图平衡，而不是单人/PVE。

有关单人游戏/PVE/合作战斗的更过内容，可以看[遭遇战](https://medill-east.github.io/2022/05/05/20220505-leveldesignbook-combat-encounter/)。

---

### Game balance

首先，让我们回顾一下基本的游戏平衡

#### Counters

在[石头剪刀布 （RPS）](https://zh.wikipedia.org/wiki/%E7%9F%B3%E5%A4%B4%E3%80%81%E5%89%AA%E5%AD%90%E3%80%81%E5%B8%83)中每一种行为都会被另一种行为克制。
竞技性游戏经常依赖于一种 RPS 的隐喻来实现平衡。像是街头霸王这样的格斗游戏归结为攻击/投掷/格挡（攻击克制投掷，投掷克制格挡，格挡克制攻击）。像星际争霸这样的策略战争游戏是步兵/炮兵/骑兵（步兵克制骑兵，骑兵克制炮兵，炮兵克制步兵）。这种模式因游戏和类型而异（近战/法师/射手...霰弹枪/狙击手/步枪...坦克/辅助/伤害...核心/上路/中路/打野/辅助）

从这样的观点出发，平衡意味着克制关系。如果玩家对于对手的移动/策略没有任何可能的克制办法，那么系统就是不平衡的。任何平衡的克制系统都需要 3 个以上的可选项，因此用于克制的出招（["yomi"](https://www.sirlin.net/articles/game-balance-and-yomi)）是不同于自己最初始的出招且不同于敌方出招的第三选项

![diagram comparing Rock Paper Scissors vs Attack Throw Block (right image by David Sirlin, from https://www.sirlin.net/articles/designing-yomi)](https://raw.githubusercontent.com/Medill-East/IMGStorage/master/img/PicGo-Github-PicBed/20220506113806.png)

#### Dilemmas, payoffs, dominant strategies

囚徒困境是1950年代美军智库设计的思想实验，是[博弈论](https://en.wikipedia.org/wiki/Game_theory)的核心概念：

> 犯罪团伙的两名罪犯被捕。每个囚犯单独监禁，无法与他人交流。每个囚犯都有机会通过作证对方犯罪来背叛，或是沉默来与对方合作。可能的结果：
> - AB 彼此背叛，各自服刑两年
> - A 背叛，B 沉默，A 将被释放，B 服刑三年
> - A 沉默，B 背叛，A 服刑三年，B 释放
> - AB 都沉默，每人服刑一年

以下是表示为回报矩阵的可能结果，其中监禁年数用负分表示，目标是最大化最高分：

| |B 沉默（合作）|B 背叛（敌对）|
|:----|:----|:----|
|A 沉默（合作）|A -1 B -1|A -3 B 0|
|A 背叛（敌对）|A 0 B -3|A -2 B -2|

在这个标准囚徒困境中，博弈论者认为玩家应该总是选择背叛。 为什么？ 假设你是 A，如果 B 配合，那么你应该背叛，因为 0 年的监禁比 1 年的监禁要好； 即使 B 背叛，那你也应该背叛，因为 2 年监禁比 3 年监禁要好。

囚徒困境在英国游戏节目金球奖的最后一轮“Split or Steal”中最为流行：
<iframe width="485" height="273" src="https://www.youtube.com/embed/S0qjK3TWZE8" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>
出于这个原因，背叛是一种优势策略，因为其他玩家做什么并不重要。 总是选择背叛能获得最多的胜利，最坏的情况是平局。 就成本/积分而言，如果您总是背叛其他玩家，您实际上不会输。 要了解原因，请观看英国游戏节目 Golden Balls 中最著名的时刻（上面的视频），参赛者 Nick Corrigan 使用这种优势策略对抗另一位参赛者 Ibrahim Hussein 以取胜。

从这个角度来看，**平衡意味着在你的系统中避免出现能获得最高理论收益的优势策略**。 如果存在一个优势策略，那么理论上所有理性的玩家都会选择它，这使得其余策略无关紧要，因此是不平衡的。

#### Feedback loops

加热器是一种简单的自平衡系统。当加热器检测到太冷时，它会加热；当加热器检测到太热时，它会停止加热。在[系统动力学](https://en.wikipedia.org/wiki/System_dynamics)中，这个负反馈回路（negative feedback loop）是一个平衡回路，因为它稳定了系统的状态。相比之下，想象一个加热器，当变得更热时，它继续加热，最终导致着火并烧毁房子——这是一个正反馈循环（positive feedback loop），一个加强自身效果的强化循环。

在游戏中，**平衡的循环给予处于劣势的玩家翻盘的机会**。例如，赛车游戏通常会通过给予他们更快的速度奖励（例如 Gran Turismo 中的人工智能汽车）或更好的物品（例如马里奥赛车中的蓝色冲刺）来“左右局势”，从而使比赛感觉更刺激和有竞争性。然而，这也可能导致（对于优势玩家的）不公平，或者让人感觉像是人为制造的旷日持久的僵局。强化循环有助于更强大的玩家增加他们的优势，就像在任何资源产生更多资源的游戏中一样（例如，在反恐精英中，金钱可以买到更好的枪，这使得杀戮更容易，赚更多的钱，买更好的枪......等等。 ）。

![Dynamic stock and flow diagram of model _New product adoption_ (model from article by John Sterman (https://en.wikipedia.org/wiki/John_Sterman "John Sterman") 2001)](https://raw.githubusercontent.com/Medill-East/IMGStorage/master/img/PicGo-Github-PicBed/Adoption_SFD_ANI_s.gif)

#### Balancing for feel

游戏平衡现在看起来像是一个可以证明的数学问题——如果结合所有的克制关系、反馈循环和数字，那么你的游戏或关卡现在就完美平衡了！

看哪，标准石头剪刀布的完美平衡收益矩阵：

| |B 出石头|B 出布|B 出剪刀|
|:----|:----|:----|:----|
|A 出石头|A: 0  ,  B: 0|A: 0  ,  B: +1|A: +1  ,  B: 0|
|A 出布|A: +1 , B: 0|A: 0 , B: 0|A: 0 , B: +1|
|A 出剪刀|A: 0 , B: +1|A: +1 , B: 0|A: 0 , B: 0|

理论上，石头剪刀布是完美平衡的，所有选项有着相同胜率。 没有导致连续获胜的强化循环，过去的回合不会影响未来的回合。 这种完美的平衡是否让石头剪刀布成为有史以来最伟大的游戏？相反，有些人可能会说完美的平衡最终使它成为一个无聊的游戏！ 所有的出招感觉都是一样的，没有办法冒很大的风险来获得丰厚的回报，并且有 33% 的几率无事发生。

不平衡的克制、优势策略或失控的负反馈循环在游戏中不一定是坏事。 如果优势策略实现了我们的体验目标，那么，让它存在！即使它不那么让人难以抉择，使用优势策略仍然会让人感到戏剧性和影响力。 除非是非常明显的胜利，否则普通胜利的冲击可能并不强烈。

![](https://raw.githubusercontent.com/Medill-East/IMGStorage/master/img/PicGo-Github-PicBed/20220506224943.png)

若想让“石头”感觉像是一个重大的戏剧性的决定：
| |B 出石头|B 出布|B 出剪刀|
|:----|:----|:----|:----|
|A 出石头|A: -10 , B: -10|A: 0 , B: +5|A: +15 , B: 0|
|A 出布|A: +5 , B: 0|A: 0 , B: 0|A: 0 , B: +1|
|A 出剪刀|A: 0 , B: +15|A: +1 , B: 0|A: 0 , B: 0|

Journey 是一款游戏，玩家可以在彼此附近“啁啾”以补充其他玩家的跳跃能量。 合作显然是这里的主导战略，但这就是重点：

| |B 叽喳（合作）|B 不叽喳（不合作）|
|:----|:----|:----|
|A 叽喳（合作）|A: +1 jump , B: +1 jump|A: +0 jump , B: +1 jump|
|A 不叽喳（不合作）|A: +1 jump , B: +0 jump|A: +0 jump , B: +0 jump|

这也意味着：一个平衡的游戏/关卡通常并不是我们所想要的

#### Fairness

公平是玩家对平衡的心理感知。但公平与否与是否真的平衡其实并不一定相关。通常竞技性的多人地图应为双方提供 50 % 的平均胜率。

一般优先考虑公平而不是平衡。公平并不是完美数学，而是理解玩家体验和反应。玩家就是事实的制定者，如果玩家都说 2+2=5，那就等于 5 又有何妨。

游戏设计师对“公平”的定义不同。 [David Sirlin 将公平定义](https://www.sirlin.net/articles/balancing-multiplayer-games-part-3-fairness)为“技巧水平相同的玩家有平等的获胜机会，无论他们的开局条件如何。”

##### Match/ tournament design

规则和程序会影响玩家使用地图的方式，特别是在竞技性的多人游戏中。

- 换边。当双方在比赛中切换阵营时，地图平衡的重要性会降低。
- 层级列表。常见于 MOBA 和格斗游戏中。将不同等级、角色、装备等进行等级分类，仅在相同等级内平衡。 Sirlin 认为所有 S 级（过于好）和 F 级（过于差）角色都该被重新设计。
- 锦标赛。竞技性多人锦标赛的分支设计是一门完整的科学，可以说这基本上是元关卡设计。开放式/封闭式？循环赛/淘汰赛？一支队伍在某地图上比另一只队伍更拿手怎么办？队伍可以否决地图吗？地图池怎么决定？

![photo of the Green Monster wall at Fenway Park by "wallyg" under CC-BY license (https://commons.wikimedia.org/wiki/File:Fenway_Park_Home_Plate_and_Green_Monster.jpg)](https://raw.githubusercontent.com/Medill-East/IMGStorage/master/img/PicGo-Github-PicBed/20220506232146.png)

以下是关于上图的解说，直翻：

> 例如，上图是美国波士顿美国职棒大联盟芬威球场左侧场地后侧的一堵异常高大的绿墙“绿魔”。在关卡设计和地图平衡方面，绿魔在场上为防守团队提供了巨大的优势；绿魔如此高（11.3米），击球手很难击出本垒打翻墙。
> 
> 但在整个棒球比赛的大背景下，球队在多局比赛中反复转换角色，这是公平的，因为两支球队都处于类似的劣势。整体游戏设计框架我们如何理解平衡，有时地图平衡甚至有些无关紧要。
> 
> （棒球书呆子争论绿色怪物是否对击球手不利。击球手可以瞄准墙壁并将球从墙上反弹，这对于左外野手来说更难接球。左撇子投手在芬威经常遭受更糟糕的统计，因为右-击球手在这些“墙球双打”中得分更多。）

---

### Map balance

地图平衡涉及以下方面：

- 实用性：该区域有用/有趣？为什么玩家到这里/在这里停留？
- 成本：区域是否容易到达/停留？玩家是否需要耗费大量时间/资源才能这么做？玩家在这里会让别的地方更脆弱吗？
- 信息：玩家知道这里存在吗？玩家必须追踪/记忆多少信息才能使用该区域？有隐藏成本吗？误解会发生什么有趣的事吗？

关卡设计目标并不是最大化实用性。在关卡设计中设计一个总是有用（高实用性）、容易到达（低成本）、明显（可见信息）的“完美”区域实际上并不理想。因为所有“理性”玩家都会选这样的地区。那构建其他地区的意义何在？

理想情况下，地图的每个部分都应该有特定的用途，具体取决于游戏状态，并通过情境弱点阻止玩家停留太久，通过有限的信息过滤让玩家犯有趣的错误。

#### Territory/ map control

领地：玩家可追踪，防御，且通常从中受益的区域。

拥有更多领地就有更多地图控制权。

![map control diagram with "P" (player) on left, and "E" (enemy) territory on right -- from "The Door Problem of Combat Design" by Andrew Yoder](https://raw.githubusercontent.com/Medill-East/IMGStorage/master/img/PicGo-Github-PicBed/20220506233409.png)

#### Chokepoints

领土通常以阻塞点（chokepoints），即较小的区域或通道为界，这些区域可以被占领以防御敌人入侵。

在多人 PvP 地图中，在地图上分布 3-4 个阻塞点，每条路一个阻塞点。 不应该能够从一个点覆盖所有阻塞点。

例如，在 Counter-Strike 地图 de_cache 中，上车道  (A) 有两个小阻塞点，中车道有一个大阻塞点，而下车道 (B) 有一个大阻塞点。 
反恐（CT）小组的工作是保护橙色炸弹点，这两个炸弹点在开始时都牢牢地在他们的领土内（战线左侧）。 CT 有一种安全的方式从中间迂回到 A，但 T 可以从两个阻塞点攻击 A。 B 更靠近 CT 和 Ts，但从 B 迂回需要更长的时间。

![battle line and chokepoint breakdown on de_cache by Sal Garozzo and Shawn Snelling for Counter-Strike: Global Offensive, from GDC 2015: Community Level Design for Competitive CS:GO](https://raw.githubusercontent.com/Medill-East/IMGStorage/master/img/PicGo-Github-PicBed/20220506233744.png)


---

## Backlink

- [Level Design Book 随译/笔记](https://medill-east.github.io/2022/04/29/20220428-leveldesignbook-toc/)

---

## 暂告段落

后面有些部分感觉并未写完。毕竟本“书”还处于不断填坑过程中，暂时打算等坑再填填再来继续随译/笔记。

至目前为止其实看下来更多是一个体系梳理的感觉，但要真正落到生产设计中，感觉还需要更精细化和深入的内容。后面可能会暂时转向关卡设计的另一本书。

