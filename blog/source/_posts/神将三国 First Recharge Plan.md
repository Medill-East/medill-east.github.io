---
title: 神将三国首充策划案
top: false
cover: false
img: https://raw.githubusercontent.com/Medill-East/IMGStorage/master/img/PicGo-Github-PicBed/10291627172769_.pic_hd.jpg
toc: true
mathjax: true
date: 2021-07-26 12:42:19
password:
summary: 最近在投递游戏策划相关岗位，以 4399 神将三国首充系统为例，尝试对其策划案进行拆解。
tags: 
  - Game 
  - Portfolio
categories: Study-Game-Proposal

---

# 神将三国首充策划案

## 版本更新记录

| 日期      | 版本  | 说明        |
|-----------|-------|-------------|
| 20210725  | 1.0   | 初版策划案  |

## 概述

通过让玩家完成首充，体会到充值带来的能力提升，从而培养玩家付费习惯。

## 需求定位

-   需要达成的目标
    -   使玩家付费
    -   让首充玩家体会到充值带来的提升/拉开与非付费玩家的差距
    -   培养玩家付费习惯
-   需要考虑的因素
    -   如何让玩家发现并愿意花钱
    -   奖励设定
        -   高性价比
    -   如何培养玩家付费习惯

## 功能需求

### 规则

-   玩家需要从未进行过充值。
-   在游戏主界面中显示【首充】按钮，点击后将进入【首充】系统页面，点击【首充】页面中的【前往充值】按钮后进入【充值】系统页面。
-   完成首充后获取相应充值奖励。
-   完成首充后根据条件可获取首充奖励。
-   完成首充后根据限制条件（如只能购买一次）对相应系统状态进行更新。

### 流程

<img src="https://raw.githubusercontent.com/Medill-East/IMGStorage/master/img/PicGo-Github-PicBed/20210726123351.png" style="zoom: 67%;" />

### 配置表

<style type="text/css">
.tg  {border-collapse:collapse;border-spacing:0;}
.tg td{border-color:black;border-style:solid;border-width:1px;font-family:Arial, sans-serif;font-size:14px;
  overflow:hidden;padding:10px 5px;word-break:normal;}
.tg th{border-color:black;border-style:solid;border-width:1px;font-family:Arial, sans-serif;font-size:14px;
  font-weight:normal;overflow:hidden;padding:10px 5px;word-break:normal;}
.tg .tg-1wig{font-weight:bold;text-align:left;vertical-align:top}
.tg .tg-baqh{text-align:center;vertical-align:top}
.tg .tg-fymr{border-color:inherit;font-weight:bold;text-align:left;vertical-align:top}
.tg .tg-0lax{text-align:left;vertical-align:top}
</style>
<table class="tg">
<thead>
  <tr>
    <th class="tg-fymr">涉及页面 </th>
    <th class="tg-1wig">元素名称 </th>
    <th class="tg-1wig">元素命名 </th>
    <th class="tg-1wig">属性名称 </th>
    <th class="tg-1wig">属性命名举例 </th>
    <th class="tg-1wig">值举例（对应 ICON 的美术字） </th>
  </tr>
</thead>
<tbody>
  <tr>
    <td class="tg-0lax" rowspan="2">游戏主界面 </td>
    <td class="tg-0lax" rowspan="2">【首充】按钮 </td>
    <td class="tg-baqh" rowspan="2">butt_firstRecharge </td>
    <td class="tg-0lax">名称 </td>
    <td class="tg-0lax">text_firstRecharge </td>
    <td class="tg-0lax">首充 </td>
  </tr>
  <tr>
    <td class="tg-0lax">图标 </td>
    <td class="tg-0lax">icon_firstRecharge </td>
    <td class="tg-0lax"> </td>
  </tr>
  <tr>
    <td class="tg-0lax" rowspan="2">【首充】页面 </td>
    <td class="tg-0lax">【X】按钮 </td>
    <td class="tg-0lax">butt_FRreturn </td>
    <td class="tg-0lax">图标 </td>
    <td class="tg-0lax">icon_FRreturn </td>
    <td class="tg-0lax"> </td>
  </tr>
  <tr>
    <td class="tg-0lax">【前往充值】按钮 </td>
    <td class="tg-0lax">butt_ FRrecharge </td>
    <td class="tg-0lax">名称 </td>
    <td class="tg-0lax">text_FRrecharge </td>
    <td class="tg-0lax">前往充值 </td>
  </tr>
  <tr>
    <td class="tg-0lax" rowspan="9">【充值页面-新手特惠】页面 </td>
    <td class="tg-0lax">【X】按钮 </td>
    <td class="tg-0lax">butt_rechargeReturn </td>
    <td class="tg-0lax">图标 </td>
    <td class="tg-0lax">icon_rechargeReturn </td>
    <td class="tg-0lax"> </td>
  </tr>
  <tr>
    <td class="tg-0lax" rowspan="3">对应奖励 </td>
    <td class="tg-0lax" rowspan="3">elem_rechargeRewards </td>
    <td class="tg-0lax">名称 </td>
    <td class="tg-0lax">text_rechargeRewards </td>
    <td class="tg-0lax">铜币 </td>
  </tr>
  <tr>
    <td class="tg-0lax">图标 </td>
    <td class="tg-0lax">icon_rechargeRewards </td>
    <td class="tg-0lax">- </td>
  </tr>
  <tr>
    <td class="tg-0lax">数量 </td>
    <td class="tg-0lax">num_rechargeRewards </td>
    <td class="tg-0lax">10000 </td>
  </tr>
  <tr>
    <td class="tg-0lax">价格按钮 </td>
    <td class="tg-0lax">butt_price </td>
    <td class="tg-0lax">价格 <br> </td>
    <td class="tg-0lax">text_price </td>
    <td class="tg-0lax">免费 <br>￥6 </td>
  </tr>
  <tr>
    <td class="tg-0lax" rowspan="2">限制条件 </td>
    <td class="tg-0lax" rowspan="2">elem_restrictions </td>
    <td class="tg-0lax">名称 </td>
    <td class="tg-0lax">text_restrictions </td>
    <td class="tg-0lax">限购 1 次 </td>
  </tr>
  <tr>
    <td class="tg-0lax">图标 </td>
    <td class="tg-0lax">icon_restrictions </td>
    <td class="tg-0lax"> </td>
  </tr>
  <tr>
    <td class="tg-0lax" rowspan="2">已有充值点 </td>
    <td class="tg-0lax" rowspan="2">elem_rechargePoints </td>
    <td class="tg-0lax">图标 </td>
    <td class="tg-0lax">icon_gold </td>
    <td class="tg-0lax">- </td>
  </tr>
  <tr>
    <td class="tg-0lax">数额 </td>
    <td class="tg-0lax">num_gold </td>
    <td class="tg-0lax">200 </td>
  </tr>
  <tr>
    <td class="tg-0lax">【付款失败】页面 </td>
    <td class="tg-0lax">充值失败弹窗 </td>
    <td class="tg-0lax">notice_chargeFail </td>
    <td class="tg-0lax">提示内容 </td>
    <td class="tg-0lax">text_chargeFail </td>
    <td class="tg-0lax">充值失败 购买失败 </td>
  </tr>
  <tr>
    <td class="tg-0lax" rowspan="2">【首充完成 - 第一天奖励待领取】页面 </td>
    <td class="tg-0lax">【X】按钮 </td>
    <td class="tg-0lax">butt_FRreturn </td>
    <td class="tg-0lax">图标 </td>
    <td class="tg-0lax">icon_FRreturn </td>
    <td class="tg-0lax"> </td>
  </tr>
  <tr>
    <td class="tg-0lax">【领取】按钮 </td>
    <td class="tg-0lax">butt_FRreceive </td>
    <td class="tg-0lax"> 名称 </td>
    <td class="tg-0lax">text_FRreceive </td>
    <td class="tg-0lax"> 领取 </td>
  </tr>
  <tr>
    <td class="tg-0lax" rowspan="2">【首充完成 - 第一天奖励已领取】页面 </td>
    <td class="tg-0lax">【X】按钮 </td>
    <td class="tg-0lax">butt_FRreturn </td>
    <td class="tg-0lax">图标 </td>
    <td class="tg-0lax">icon_FRreturn </td>
    <td class="tg-0lax"> </td>
  </tr>
  <tr>
    <td class="tg-0lax">【明日再来】按钮 </td>
    <td class="tg-0lax">butt_FRtomorrow </td>
    <td class="tg-0lax"> 名称 </td>
    <td class="tg-0lax">text_FRtomorrow </td>
    <td class="tg-0lax"> 明日再来 </td>
  </tr>
</tbody>
</table>

### 界面交互功能

<style type="text/css">
.tg  {border-collapse:collapse;border-spacing:0;}
.tg td{border-color:black;border-style:solid;border-width:1px;font-family:Arial, sans-serif;font-size:14px;
  overflow:hidden;padding:10px 5px;word-break:normal;}
.tg th{border-color:black;border-style:solid;border-width:1px;font-family:Arial, sans-serif;font-size:14px;
  font-weight:normal;overflow:hidden;padding:10px 5px;word-break:normal;}
.tg .tg-1wig{font-weight:bold;text-align:left;vertical-align:top}
.tg .tg-fymr{border-color:inherit;font-weight:bold;text-align:left;vertical-align:top}
.tg .tg-0lax{text-align:left;vertical-align:top}
</style>
<table class="tg">
<thead>
  <tr>
    <th class="tg-fymr">涉及页面 </th>
    <th class="tg-1wig">点击位置 </th>
    <th class="tg-1wig">元素名称 </th>
    <th class="tg-1wig">点击效果 </th>
  </tr>
</thead>
<tbody>
  <tr>
    <td class="tg-0lax">游戏主界面 </td>
    <td class="tg-0lax">【首充】按钮 </td>
    <td class="tg-0lax">首充 </td>
    <td class="tg-0lax">前往【首充】页面 </td>
  </tr>
  <tr>
    <td class="tg-0lax" rowspan="3">【首充】页面 </td>
    <td class="tg-0lax">【X】 </td>
    <td class="tg-0lax">返回 </td>
    <td class="tg-0lax">返回【游戏主界面】 </td>
  </tr>
  <tr>
    <td class="tg-0lax">【前往充值】按钮 </td>
    <td class="tg-0lax">前往充值 </td>
    <td class="tg-0lax">前往【充值】页面 </td>
  </tr>
  <tr>
    <td class="tg-0lax">对应充值奖励 </td>
    <td class="tg-0lax">- </td>
    <td class="tg-0lax">显示该奖励的物品信息 </td>
  </tr>
  <tr>
    <td class="tg-0lax">【首充页面-物品信息】 </td>
    <td class="tg-0lax">除物品信息栏外的部分或者【→】 </td>
    <td class="tg-0lax">- <br> </td>
    <td class="tg-0lax">返回【首充】页面 </td>
  </tr>
  <tr>
    <td class="tg-0lax" rowspan="3">【充值页面-新手特惠】 </td>
    <td class="tg-0lax">【→】 </td>
    <td class="tg-0lax">返回 </td>
    <td class="tg-0lax">返回【首充】页面 </td>
  </tr>
  <tr>
    <td class="tg-0lax">对应充值奖励 </td>
    <td class="tg-0lax">- </td>
    <td class="tg-0lax">显示该奖励的物品信息 </td>
  </tr>
  <tr>
    <td class="tg-0lax">充值方案对应金额 </td>
    <td class="tg-0lax">价格 </td>
    <td class="tg-0lax">调用付款系统 </td>
  </tr>
  <tr>
    <td class="tg-0lax" rowspan="2">【充值奖励领取】 </td>
    <td class="tg-0lax">对应充值奖励 </td>
    <td class="tg-0lax">- </td>
    <td class="tg-0lax">显示该奖励的物品信息 </td>
  </tr>
  <tr>
    <td class="tg-0lax">除物品信息栏外的部分 </td>
    <td class="tg-0lax">- </td>
    <td class="tg-0lax">返回【充值】页面 </td>
  </tr>
  <tr>
    <td class="tg-0lax" rowspan="3">【首充完成 - 第一天奖励待领取】 </td>
    <td class="tg-0lax">【X】 </td>
    <td class="tg-0lax">返回 </td>
    <td class="tg-0lax">返回【游戏主界面】 </td>
  </tr>
  <tr>
    <td class="tg-0lax">【领取】按钮 </td>
    <td class="tg-0lax">领取 </td>
    <td class="tg-0lax">显示领取的奖励 </td>
  </tr>
  <tr>
    <td class="tg-0lax">对应充值奖励 </td>
    <td class="tg-0lax">- </td>
    <td class="tg-0lax">显示该奖励的物品信息 </td>
  </tr>
  <tr>
    <td class="tg-0lax" rowspan="2">【首充完成 - 第一天奖励已领取】 </td>
    <td class="tg-0lax">【X】 </td>
    <td class="tg-0lax">返回 <br> </td>
    <td class="tg-0lax">返回【游戏主界面】 </td>
  </tr>
  <tr>
    <td class="tg-0lax">对应充值奖励 </td>
    <td class="tg-0lax">- </td>
    <td class="tg-0lax">显示该奖励的物品信息 </td>
  </tr>
</tbody>
</table>

## 数值需求

-   整体目标
    -   需要让首充玩家体会到很高的性价比
    -   需要让首充玩家感觉与没充值时有了提升

## 美术需求

### 涉及页面原型

#### 游戏主界面

<img src="https://4399.feishu.cn/space/api/box/stream/download/asynccode/?code=ZGE1ZjBiZTAwMzhlNDNmZDVlNTQzNTY0MTc0MzcyNzdfcm50S21hR0VEMktkancyckd3bzlRcWY2Y3V3VEF4R2hfVG9rZW46Ym94Y25iUlczaTV6VjRLVmNvb1lzdW9jOVJiXzE2MjcyOTU0MzU6MTYyNzI5OTAzNV9WNA" style="zoom: 33%;" />

#### 【首充】页面

<img src="https://raw.githubusercontent.com/Medill-East/IMGStorage/master/img/PicGo-Github-PicBed/10291627172769_.pic_hd.jpg" style="zoom: 33%;" />

#### 【充值】页面

<img src="https://raw.githubusercontent.com/Medill-East/IMGStorage/master/img/PicGo-Github-PicBed/10301627172771_.pic_hd.jpg" style="zoom:30%;" /><img src="https://raw.githubusercontent.com/Medill-East/IMGStorage/master/img/PicGo-Github-PicBed/10311627172772_.pic_hd.jpg" style="zoom: 25%;" />

#### 【付款】页面

<img src="https://raw.githubusercontent.com/Medill-East/IMGStorage/master/img/PicGo-Github-PicBed/20210726142456.png" style="zoom: 33%;" />

#### 【付款失败】页面

<img src="https://raw.githubusercontent.com/Medill-East/IMGStorage/master/img/PicGo-Github-PicBed/10351627172776_.pic_hd.jpg" style="zoom: 33%;" />

#### 【付款成功】页面

<img src="https://raw.githubusercontent.com/Medill-East/IMGStorage/master/img/PicGo-Github-PicBed/10351627172776_.pic_hd.jpg" style="zoom: 33%;" />

#### 【充值奖励获取】页面

<img src="https://raw.githubusercontent.com/Medill-East/IMGStorage/master/img/PicGo-Github-PicBed/10361627172781_.pic_hd.jpg" style="zoom: 33%;" />

#### 【首充完成 - 第一天奖励待领取】页面

<img src="https://raw.githubusercontent.com/Medill-East/IMGStorage/master/img/PicGo-Github-PicBed/10371627172783_.pic_hd.jpg" style="zoom: 33%;" />

#### 【首充完成 - 第一天奖励已领取】页面

<img src="https://raw.githubusercontent.com/Medill-East/IMGStorage/master/img/PicGo-Github-PicBed/10391627173172_.pic_hd.jpg" style="zoom: 33%;" />

### 图标 & UI & 特效需求 - ICON/位置/式样/特效

<style type="text/css">
.tg  {border-collapse:collapse;border-spacing:0;}
.tg td{border-color:black;border-style:solid;border-width:1px;font-family:Arial, sans-serif;font-size:14px;
  overflow:hidden;padding:10px 5px;word-break:normal;}
.tg th{border-color:black;border-style:solid;border-width:1px;font-family:Arial, sans-serif;font-size:14px;
  font-weight:normal;overflow:hidden;padding:10px 5px;word-break:normal;}
.tg .tg-c3ow{border-color:inherit;text-align:center;vertical-align:top}
.tg .tg-fymr{border-color:inherit;font-weight:bold;text-align:left;vertical-align:top}
.tg .tg-0pky{border-color:inherit;text-align:left;vertical-align:top}
</style>
<table class="tg">
<thead>
  <tr>
    <th class="tg-fymr">涉及页面 </th>
    <th class="tg-fymr">目标元素 </th>
    <th class="tg-fymr"> ICON </th>
    <th class="tg-fymr">位置 </th>
    <th class="tg-fymr">式样 </th>
    <th class="tg-fymr">特效 </th>
    <th class="tg-fymr">对应原型 </th>
  </tr>
</thead>
<tbody>
  <tr>
    <td class="tg-0pky">游戏主界面 </td>
    <td class="tg-0pky">【首充】按钮 </td>
    <td class="tg-0pky">首充能获得的奖励 </td>
    <td class="tg-0pky">需与主界面中其他 ICON 放置在一起 </td>
    <td class="tg-0pky">需要突出显示，能与别的图标区分开 </td>
    <td class="tg-0pky">按钮边缘高亮，需要能吸引玩家注意力 </td>
    <td class="tg-0pky"><img src="https://raw.githubusercontent.com/Medill-East/IMGStorage/master/img/PicGo-Github-PicBed/10381627172812_.pic_hd.jpg"> </td>
  </tr>
  <tr>
    <td class="tg-c3ow" rowspan="4">【首充】页面 </td>
    <td class="tg-0pky">【X】 </td>
    <td class="tg-0pky">叉.jpg </td>
    <td class="tg-0pky">屏幕右上方 </td>
    <td class="tg-0pky">符合整体美术风格 </td>
    <td class="tg-0pky">- </td>
    <td class="tg-c3ow" rowspan="4"> <br><img src="https://raw.githubusercontent.com/Medill-East/IMGStorage/master/img/PicGo-Github-PicBed/10291627172769_.pic_hd.jpg"> </td>
  </tr>
  <tr>
    <td class="tg-0pky">首充奖励中最好的奖励 </td>
    <td class="tg-0pky">奖励的图片 </td>
    <td class="tg-0pky">画面主体 </td>
    <td class="tg-0pky">立绘 </td>
    <td class="tg-0pky">动态显示 </td>
  </tr>
  <tr>
    <td class="tg-0pky">对应充值奖励 </td>
    <td class="tg-0pky">对应奖励的图标 </td>
    <td class="tg-0pky">主体奖励下方 </td>
    <td class="tg-0pky">分天显示 <br>每个奖励用框体框柱 <br>每个奖励根据其物品等级用不同颜色框体及颜色显示 </td>
    <td class="tg-0pky">- </td>
  </tr>
  <tr>
    <td class="tg-0pky">【前往充值】按钮 </td>
    <td class="tg-0pky">前往充值美术字 </td>
    <td class="tg-0pky">首充奖励下方 </td>
    <td class="tg-0pky">显示在框体中 </td>
    <td class="tg-0pky">- </td>
  </tr>
  <tr>
    <td class="tg-c3ow" rowspan="6">【充值页面-新手特惠】 </td>
    <td class="tg-0pky">充值方案的分类 </td>
    <td class="tg-0pky">宝箱 </td>
    <td class="tg-0pky">每个充值方案的左方 </td>
    <td class="tg-0pky">符合整体美术风格 </td>
    <td class="tg-0pky">- </td>
    <td class="tg-c3ow" rowspan="6"> <br><img src="https://raw.githubusercontent.com/Medill-East/IMGStorage/master/img/PicGo-Github-PicBed/10311627172772_.pic_hd.jpg"> </td>
  </tr>
  <tr>
    <td class="tg-0pky">对应充值奖励 </td>
    <td class="tg-0pky">对应奖励的图标 </td>
    <td class="tg-0pky">每个充值方案的主体 </td>
    <td class="tg-0pky">每个奖励用框体框柱 <br>每个奖励根据其物品等级用不同颜色框体及颜色显示 </td>
    <td class="tg-0pky">- </td>
  </tr>
  <tr>
    <td class="tg-0pky">充值方案的特殊说明 </td>
    <td class="tg-0pky">对应说明的美术字 </td>
    <td class="tg-0pky">每个充值方案的右方 </td>
    <td class="tg-0pky">挂坠 </td>
    <td class="tg-0pky">- </td>
  </tr>
  <tr>
    <td class="tg-0pky">充值方案的价格 </td>
    <td class="tg-0pky">对应价格的美术字 </td>
    <td class="tg-0pky">每个充值方案的下方 </td>
    <td class="tg-0pky">用框体框柱 <br>高对比度 </td>
    <td class="tg-0pky">- </td>
  </tr>
  <tr>
    <td class="tg-0pky">当前所有玉帛 </td>
    <td class="tg-0pky">玉帛.jpg </td>
    <td class="tg-0pky">页面左下方 </td>
    <td class="tg-0pky">见原型 </td>
    <td class="tg-0pky">- </td>
  </tr>
  <tr>
    <td class="tg-0pky">当前所有金币 </td>
    <td class="tg-0pky">金币.jpg </td>
    <td class="tg-0pky">玉帛右方 </td>
    <td class="tg-0pky">见原型 </td>
    <td class="tg-0pky">- </td>
  </tr>
  <tr>
    <td class="tg-0pky">【付款失败】 </td>
    <td class="tg-0pky">付款失败提醒 </td>
    <td class="tg-0pky">- </td>
    <td class="tg-0pky">屏幕中部 </td>
    <td class="tg-0pky">弹窗 </td>
    <td class="tg-0pky">- </td>
    <td class="tg-0pky"><img src="https://raw.githubusercontent.com/Medill-East/IMGStorage/master/img/PicGo-Github-PicBed/10351627172776_.pic_hd.jpg"> </td>
  </tr>
  <tr>
    <td class="tg-0pky">【充值奖励领取】 </td>
    <td class="tg-0pky">对应充值奖励 </td>
    <td class="tg-0pky">对应奖励的图标 </td>
    <td class="tg-0pky">主体奖励下方 </td>
    <td class="tg-0pky">每个奖励用框体框柱 <br>每个奖励根据其物品等级用不同颜色框体及颜色显示 </td>
    <td class="tg-0pky">- </td>
    <td class="tg-0pky"><img src="https://raw.githubusercontent.com/Medill-East/IMGStorage/master/img/PicGo-Github-PicBed/10361627172781_.pic_hd.jpg"> </td>
  </tr>
  <tr>
    <td class="tg-c3ow" rowspan="4">【首充完成 - 第一天奖励待领取】 </td>
    <td class="tg-0pky">【X】 </td>
    <td class="tg-0pky">叉.jpg </td>
    <td class="tg-0pky">屏幕右上方 </td>
    <td class="tg-0pky">符合整体美术风格 </td>
    <td class="tg-0pky">- </td>
    <td class="tg-c3ow" rowspan="4"> <br><img src="https://raw.githubusercontent.com/Medill-East/IMGStorage/master/img/PicGo-Github-PicBed/10371627172783_.pic_hd.jpg"> </td>
  </tr>
  <tr>
    <td class="tg-0pky">首充奖励中最好的奖励 </td>
    <td class="tg-0pky">奖励的图片 </td>
    <td class="tg-0pky">画面主体 </td>
    <td class="tg-0pky">立绘 </td>
    <td class="tg-0pky">动态显示 </td>
  </tr>
  <tr>
    <td class="tg-0pky">对应充值奖励 </td>
    <td class="tg-0pky">对应奖励的图标 </td>
    <td class="tg-0pky">主体奖励下方 </td>
    <td class="tg-0pky">分天显示 <br>每个奖励用框体框柱 <br>每个奖励根据其物品等级用不同颜色框体及颜色显示 </td>
    <td class="tg-0pky">- </td>
  </tr>
  <tr>
    <td class="tg-0pky">【领取】按钮 </td>
    <td class="tg-0pky">领取美术字 </td>
    <td class="tg-0pky">首充奖励下方 </td>
    <td class="tg-0pky">显示在框体中 <br>高对比度 </td>
    <td class="tg-0pky">- </td>
  </tr>
  <tr>
    <td class="tg-c3ow" rowspan="5">【首充完成 - 第一天奖励已领取】 </td>
    <td class="tg-0pky">【X】 </td>
    <td class="tg-0pky">叉.jpg </td>
    <td class="tg-0pky">屏幕右上方 </td>
    <td class="tg-0pky">符合整体美术风格 </td>
    <td class="tg-0pky">- </td>
    <td class="tg-c3ow" rowspan="5"> <br><img src="https://raw.githubusercontent.com/Medill-East/IMGStorage/master/img/PicGo-Github-PicBed/10391627173172_.pic_hd.jpg"> </td>
  </tr>
  <tr>
    <td class="tg-0pky">首充奖励中最好的奖励 </td>
    <td class="tg-0pky">奖励的图片 </td>
    <td class="tg-0pky">画面主体 </td>
    <td class="tg-0pky">立绘 </td>
    <td class="tg-0pky">动态显示 </td>
  </tr>
  <tr>
    <td class="tg-0pky">对应充值奖励 <br> </td>
    <td class="tg-0pky">对应奖励的图标 </td>
    <td class="tg-0pky">主体奖励下方 </td>
    <td class="tg-0pky">分天显示 <br>每个奖励用框体框柱 <br>每个奖励根据其物品等级用不同颜色框体及颜色显示 </td>
    <td class="tg-0pky">- </td>
  </tr>
  <tr>
    <td class="tg-0pky">【已领取】提示 </td>
    <td class="tg-0pky">已领取.jpg </td>
    <td class="tg-0pky">显示在已领取的奖励前面 </td>
    <td class="tg-0pky">半透明 <br>将已领取的奖励置为已领取状态 </td>
    <td class="tg-0pky">- </td>
  </tr>
  <tr>
    <td class="tg-0pky">【明日再来】按钮 </td>
    <td class="tg-0pky">明日再来美术字 </td>
    <td class="tg-0pky">首充奖励下方 </td>
    <td class="tg-0pky">显示在框体中 </td>
    <td class="tg-0pky">- </td>
  </tr>
</tbody>
</table>