---
title: 20230115 - Name Files Logically
top: false
cover: false
img: https://raw.githubusercontent.com/Medill-East/IMGStorage/master/img/PicGo-Github-PicBed/20230115180746.png
toc: true
mathjax: false
date: 2023-01-15 18:36:46
password:
summary: 观看 Masahiro Sakurai on Creating Games 的视频，了解游戏文件命名！
tags: 
  - Game 
  - Masahiro-Sakurai-on-Creating-Games
  - Learning Notes
categories: Study-Game-Notes

---

## What

观看 Masahiro Sakurai on Creating Games 的视频，了解游戏文件命名！

## 视频链接

<iframe width="560" height="315" src="https://www.youtube.com/embed/XMzR5mJHPDg" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>


## 内容

## K01 - Name Files Logically

![](https://raw.githubusercontent.com/Medill-East/IMGStorage/master/img/PicGo-Github-PicBed/20230115180746.png)

- 会更多强调一些通用问题

![](https://raw.githubusercontent.com/Medill-East/IMGStorage/master/img/PicGo-Github-PicBed/Jan-15-2023-18-11-16.gif)

- 这样的一个动作 可能会有不同的叫法 special up move/up special/special up 等等
- 但是开发团队中应该有一个统一的名称
- 原因
	- 游戏中的每一个动作都有一个对应的文件名，也可称之为标签（labels）
	- 这个命名方式在初代大乱斗时期已经决定，并且沿用至今
	- 所有普通攻击开头都是 Attack
		- Neutral Attack 的命名是 Attack1
		- Smash Attack 的命名是 Attack4
		- Neutral Attack Combo 被命名为 Attack11/Attack12/Attack13
	- 所有特殊攻击开头都是 Special
	- Tilt attacks, smash attacks, special moves 会受到输入方向的影响
		- centered stick 就是 N/neutral
		- Up 是 Hi
		- Side 是 S
		- down 是 Lw
		- 空中操作是 Air
		- 如此，一个 side smash attack 就会被命名为 `AttackS4`
		- 一个 forward aerial attack 就是 `AttackAirF`


![普通攻击](https://raw.githubusercontent.com/Medill-East/IMGStorage/master/img/PicGo-Github-PicBed/Jan-15-2023-18-16-29.gif)

![特殊攻击](https://raw.githubusercontent.com/Medill-East/IMGStorage/master/img/PicGo-Github-PicBed/Jan-15-2023-18-18-14.gif)

![不同方向输入的影响](https://raw.githubusercontent.com/Medill-East/IMGStorage/master/img/PicGo-Github-PicBed/Jan-15-2023-18-22-06.gif)

- 这样的好处在于
	- 人们一看到明明就知道其所指代的动作
	- 所有东西都保持整洁和有序
		- 同类动作会自动被放到一起
		- 如果把方向标识放在最前，就会打乱排序

- 问题
	- 为何在游戏中要叫它 `Up Special` 呢
		- 因为从玩家视角看来，方向优先

### 总结

- 让开发文件命名保持简洁有序和便于理解，这样刚接触项目的人第一次寻找的时候也能一眼知道文件所指代的内容
- 如果命名太短了，可能会让人觉得难以理解
- 另外一点是
	- 要避免使用日文罗马音，而是使用英语，以便通用使用
