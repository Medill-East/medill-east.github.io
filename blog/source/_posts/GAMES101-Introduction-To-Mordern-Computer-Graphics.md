---
title: GAMES101-Introduction To Mordern Computer Graphics
top: false
cover: false
img: https://raw.githubusercontent.com/Medill-East/IMGStorage/master/img/PicGo-Github-PicBed/20210716121802.png
toc: false
mathjax: true
date: 2021-07-16 07:04:19
password:
summary: 为投递腾讯的技术研究-计算机图形学岗位，其中要求熟练掌握计算机图形学基本理论和算法，遂学习之，特此记录。
tags: ComputerGraphics
categories: Study-CS-CG

---

# GAMES101——现代计算机图形学入门笔记

## Why Note

为投递腾讯的技术研究-计算机图形学岗位，其中要求熟练掌握计算机图形学基本理论和算法，遂学习之，特此记录。

## What

- 以下基本信息引用自[课程官网](http://games-cn.org/intro-graphics/)：
  - **课程简介**
    - 本课程将全面而系统地介绍现代计算机图形学的四大组成部分：（1）光栅化成像，（2）几何表示，（3）光的传播理论，以及（4）动画与模拟。每个方面都会从基础原理出发讲解到实际应用，并介绍前沿的理论研究。通过本课程，你可以学习到计算机图形学背后的数学和物理知识，并锻炼实际的编程能力。
    - 顾名思义，作为入门，本课程会尽可能的覆盖图形学的方方面面，把每一部分的基本概念都尽可能说清楚，让大家对计算机图形学有一个完整的、自上而下的全局把握。全局的理解很重要，学完本课程后，你会了解到图形学不等于OpenGL，不等于光线追踪，而是一套生成整个虚拟世界的方法。从本课程的标题，大家还可以看到“现代”二字，也就是说，这门课所要给大家介绍的都是现代化的知识，也都是现代图形学工业界需要的图形学基础。
    - 本课程与其它图形学教程还有一个重要的区别，那就是本课程不会讲授OpenGL，甚至不会提及这个概念。本课程所讲授的内容是图形学背后的原理，而不是如何使用一个特定的图形学API。在学习完这门课的时候，你一定有能力自己使用OpenGL写实时渲染的程序。另外，本课程并不涉及计算机视觉、图像视频处理、深度学习，也不会介绍游戏引擎与三维建模软件的使用。
    - 具体课程内容请参见课程大纲:[http://games-cn.org/intro-graphics。](http://games-cn.org/intro-graphics%E3%80%82)
  - **教师简介**
    - 闫令琪，博士，加州大学圣芭芭拉分校（UCSB）助理教授。闫令琪教授于2013年在清华大学获得学士学位，并于2018年在加州大学伯克利分校（UCB）获得博士学位。他的主要研究方向是真实感图形渲染（旧称绘制），具体请参考学术主页：[https://sites.cs.ucsb.edu/~lingqi/。简而言之，闫令琪教授目前有三个成就：（1）在图形渲染领域，他保持着博士期间（5年）以第一作者身份发表7篇SIGGRAPH系列论文的最高纪录（SIGGRAPH，SIGGRAPH](https://sites.cs.ucsb.edu/~lingqi/%E3%80%82%E7%AE%80%E8%80%8C%E8%A8%80%E4%B9%8B%EF%BC%8C%E9%97%AB%E4%BB%A4%E7%90%AA%E6%95%99%E6%8E%88%E7%9B%AE%E5%89%8D%E6%9C%89%E4%B8%89%E4%B8%AA%E6%88%90%E5%B0%B1%EF%BC%9A%EF%BC%881%EF%BC%89%E5%9C%A8%E5%9B%BE%E5%BD%A2%E6%B8%B2%E6%9F%93%E9%A2%86%E5%9F%9F%EF%BC%8C%E4%BB%96%E4%BF%9D%E6%8C%81%E7%9D%80%E5%8D%9A%E5%A3%AB%E6%9C%9F%E9%97%B4%EF%BC%885%E5%B9%B4%EF%BC%89%E4%BB%A5%E7%AC%AC%E4%B8%80%E4%BD%9C%E8%80%85%E8%BA%AB%E4%BB%BD%E5%8F%91%E8%A1%A87%E7%AF%87SIGGRAPH%E7%B3%BB%E5%88%97%E8%AE%BA%E6%96%87%E7%9A%84%E6%9C%80%E9%AB%98%E7%BA%AA%E5%BD%95%EF%BC%88SIGGRAPH%EF%BC%8CSIGGRAPH) Asia，Transaction on Graphics）；（2）他的博士论文于2019年获得SIGGRAPH最佳博士论文奖，并得到官方盛赞“每章都可以作为一篇独立的博士论文”；（3）他的科研成果被直接应用于工业界，如影片《猩球崛起3：终极之战》与《狮子王2019》，以及与 NVIDIA 合作推动了实时光线追踪技术的产生；（4）在本课程的第一节课上，大家会了解到第四点也是最重要的一点：）
  - **直播方式**
    - [GAMES虎牙直播间webinar.games-cn.org](http://xn--gameswebinar-pf6y831lkpos31d4u1c.games-cn.org/)
  - **课程主页：**
    - [https://sites.cs.ucsb.edu/~lingqi/teaching/games101.html](https://sites.cs.ucsb.edu/~lingqi/teaching/games101.html)
  - **课程BBS：**
    - [http://games-cn.org/forums/forum/graphics-intro/](http://games-cn.org/forums/forum/graphics-intro/)
  - **课程PPT和视频：**
    - [http://games-cn.org/graphics-intro-ppt-video/](http://games-cn.org/graphics-intro-ppt-video/)
  - **课程需求：**
    - 【必须】：高等数学（微积分、线性代数）、算法、数据结构
    - 【非必须】：信号处理、数值分析、大学物理（光学）
  - **课程安排：**
    - 【课时】：共安排20节课，每节一小时，每周两节，安排在北京时间周二和周五上午10:00-11:00，2020年2月11日开始
    - 【作业（非必须）】：共7次小作业，1次大作业，全部是编程任务，会提供代码框架。作业不作强制要求，自愿完成
    - 【考试】：无考试安排
    - 【其它】：中文授课，英文课件，采用直播互动形式，以轻松愉快为主，每课结束当天会放出录像
  - **教材：**
    - 【非必须】：Steve Marschner and Peter Shirley, “Fundamentals of Computer Graphics”, 第三版或更新版本。很遗憾中文版应该只有第二版，大家也可以对照着看。不过英文版写得非常好，浅显易懂，所以应该并无太大问题

## Content

1. [GAMES101-1 20200211 20210703 Overview of CG](https://medill-east.github.io/2021/07/16/games101-1-20200211-20210703-overview-of-cg/)

2. [GAMES101-2 20200214 20210704 A Swift and Brutal Introduction to Linear Algebra](https://medill-east.github.io/2021/07/16/games101-2-20200214-20210704-a-swift-and-brutal-introduction-to-linear-algebra/)

3. [GAMES101-3 20200218 20210704 Transformation](https://medill-east.github.io/2021/07/16/games101-3-20200218-20210704-transformation/)
4. [GAMES101-4 20200221 20210705 Transformation Cont](https://medill-east.github.io/2021/07/16/games101-4-20200221-20210705-transformation-cont/)
5. [GAMES101-5 20200225 20210706 07 Rasterization 1 (Triangles)](https://medill-east.github.io/2021/07/16/games101-5-20200225-20210706-07-rasterization-1-triangles/)
6. [GAMES101-6 20200228 20210708 Rasterization 2 anti - aliasing and Z - buffering](https://medill-east.github.io/2021/07/16/games101-6-20200228-20210708-rasterization-2-anti-aliasing-and-z-buffering/)
7. [GAMES101-7 20200303 20210708 Shading 1 (Illumination, Shading and Graphics Pipeline)](https://medill-east.github.io/2021/07/16/games101-7-20200303-20210708-shading-1-illumination-shading-and-graphics-pipeline/)
8. [GAMES101-8 20200306/20210708 Shading 2 (Shading, Pipeline and Texture Mapping)](https://medill-east.github.io/2021/07/16/games101-8-20200306-20210708-shading-2-shading-pipeline-and-texture-mapping/)
9. 



