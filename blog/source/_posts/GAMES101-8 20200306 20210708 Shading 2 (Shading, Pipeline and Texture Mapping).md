title: GAMES101-8 20200306/20210708 Shading 2 (Shading, Pipeline and Texture Mapping)
top: false
cover: false
img: https://raw.githubusercontent.com/Medill-East/IMGStorage/master/img/PicGo-Github-PicBed/20210709114026.png
toc: true
mathjax: true
date: 2021-07-16 12:38:45
password:
summary: Shading, Pipeline, Texture Mapping.
tags: ComputerGraphics
categories: Study-CS-CG

---

# 8 20200306/20210708 Shading 2 (Shading, Pipeline and Texture Mapping)

## A Simple Shading Model (Blinn-Phong Reflectance Model)

### Diffuse Term (last time)

### Specular Term (Blinn-Phong)

<img src="https://raw.githubusercontent.com/Medill-East/IMGStorage/master/img/PicGo-Github-PicBed/20210709111209.png" alt="Specular Term (Blinn-Phong)" style="zoom: 25%;" />

- 高光项是因为观察方向和镜面反射方向足够接近（$\bf{v,R}$ 足够接近）
- 相当于法线方向 $\vec n$ 和半程向量 $\vec h$（即 $\bf{I,v}$ 向量加和后归一的方向）很接近
- diffuse
$L_d = k_d (I/r^2)\max(0,\bf{n · l})$
- specular
  $L_s = k_s (I/r^2)\max(0,\cos \alpha)^p\\
  = k_s (I/r^2)\max(0,\bf{n · h})^p$
    - 这里按理也要考虑能量吸收 $\max(0,\bf{n · l})$
      但因为 blinn-phong 是经验模型 所以简化掉了
      
    - $p$ 指数为高光修正 用于控制高光可见范围  为保证只有小范围能看到高光 可能值为 100-200
  
        <img src="https://raw.githubusercontent.com/Medill-East/IMGStorage/master/img/PicGo-Github-PicBed/20210709112445.png" alt="Cosine Power Plots" style="zoom:33%;" />

        <img src="https://raw.githubusercontent.com/Medill-East/IMGStorage/master/img/PicGo-Github-PicBed/20210709112607.png" alt="Specular Term (Blinn-Phong)" style="zoom:33%;" />

### Ambient Term (Blinn-Phong)

<img src="https://raw.githubusercontent.com/Medill-East/IMGStorage/master/img/PicGo-Github-PicBed/20210709112712.png" alt="Ambient Term (Blinn-Phong)" style="zoom:33%;" />

- $L_a = k_a I_a$
    - 环境光不管从哪里进来 和 v 无关
    - 假设在哪里看都一样    和 w 无关
    - 环境光是常数 作用是保证没有地方是完全黑的
    - 精确计算需要环境光照

### Sum: Blinn-Phong Reflection Model

<img src="https://raw.githubusercontent.com/Medill-East/IMGStorage/master/img/PicGo-Github-PicBed/20210709112858.png" alt="Sum: Blinn-Phong Reflection Model" style="zoom:33%;" />

- $L = L_a + L_d + L_s$

# Shading Frequencies 着色频率

<img src="https://raw.githubusercontent.com/Medill-East/IMGStorage/master/img/PicGo-Github-PicBed/20210709113253.png" alt="Shading Frequencies" style="zoom:33%;" />

- 着色频率：（着色粒度）着色应用在哪些点
    - 分别表示着色在平面/顶点/像素上
- 每个平面着色 (flat shading)

    <img src="https://raw.githubusercontent.com/Medill-East/IMGStorage/master/img/PicGo-Github-PicBed/20210709113347.png" alt="flat shading" style="zoom:33%;" />

- 每个顶点着色 (Gouraud shading)

    <img src="https://raw.githubusercontent.com/Medill-East/IMGStorage/master/img/PicGo-Github-PicBed/20210713181855.png" alt="Gouraud shading" style="zoom:33%;" />

    - 内部插值

- 每个像素着色 (Phong shading)

    <img src="https://raw.githubusercontent.com/Medill-East/IMGStorage/master/img/PicGo-Github-PicBed/20210716125759.png" alt="Phong shading" style="zoom:33%;" />

    - not the blinn-phong reflectance model (model 是着色模型，phong shading 是着色频率)

- 计算量开销不一定谁大

    <img src="https://raw.githubusercontent.com/Medill-East/IMGStorage/master/img/PicGo-Github-PicBed/20210709113559.png" alt="计算量开销不一定谁大" style="zoom:33%;" />

## Defining Per-Vertex Normal Vectors 算逐顶点法线

- 做顶点所关联的面的法线做加权平均

    <img src="https://raw.githubusercontent.com/Medill-East/IMGStorage/master/img/PicGo-Github-PicBed/20210709113816.png" alt="Defining Per-Vertex Normal Vectors" style="zoom:33%;" />

## Defining Per-Pixel Normal Vectors 算逐像素法线

<img src="https://raw.githubusercontent.com/Medill-East/IMGStorage/master/img/PicGo-Github-PicBed/20210709113854.png" alt="Defining Per-Pixel Normal Vectors" style="zoom:33%;" />

- 需要用重心坐标

---

> 把以上内容合起来

# Graphics (Real-time Rendering) Pipeline

<img src="https://raw.githubusercontent.com/Medill-East/IMGStorage/master/img/PicGo-Github-PicBed/20210709114026.png" alt="Graphics (Real-time Rendering) Pipeline" style="zoom:33%;" />

- Graphics Pipeline
    - vertex processing 输入一堆点
    - MVP 投影到屏幕上

        <img src="https://raw.githubusercontent.com/Medill-East/IMGStorage/master/img/PicGo-Github-PicBed/20210709114447.png" alt="Graphics Pipeline - MVP" style="zoom:33%;" />

    - Triangle Processing 形成三角形
    - Rasterization 光栅化离散成 fragments  （fragment 类比于像素）

        <img src="https://raw.githubusercontent.com/Medill-East/IMGStorage/master/img/PicGo-Github-PicBed/20210709114533.png" alt="Graphics Pipeline - Rasterization" style="zoom:33%;" />

    - Fragment Processing 着色 shading

        <img src="https://raw.githubusercontent.com/Medill-East/IMGStorage/master/img/PicGo-Github-PicBed/20210709114644.png" alt="Graphics Pipeline - Fragment Processing - Z-Buffer" style="zoom:33%;" />

        <img src="https://raw.githubusercontent.com/Medill-East/IMGStorage/master/img/PicGo-Github-PicBed/20210709114724.png" alt="Graphics Pipeline - Fragment Processing - Shading" style="zoom:33%;" />

        - 需要看到底是顶点着色还是像素着色
        - 控制顶点/像素着色的着色器：shader
        - texture mapping 纹理映射
    - 显示 output

# Shader Programs

<img src="https://raw.githubusercontent.com/Medill-East/IMGStorage/master/img/PicGo-Github-PicBed/20210709114910.png" alt="Shader Programs" style="zoom:33%;" />

- 每个顶点/fragment会执行一次 所以只考虑一个顶点/像素的操作
- 写的是通用程序
    - 如果写的是顶点操作 - vertex shader
    - 如果写的是fragment - fragment shader

    [Shadertoy BETA](http://shadertoy.com)

    <img src="https://p88.tr2.n0.cdn.getcloudapp.com/items/eDuxj2Rd/Image+2020-03-06+at+10.49.08.png?v=2373a38c9d045c08edbe031686411c97.png" alt="Snail Shader Program" style="zoom: 50%;" />

- Inigo Quilez
    - Procedurally modeled, 800 line shader.
    - http://shadertoy.com/view/ld3Gz2

---

> 线代图形学发展

# Goal: Highly Complex 3D Scenes in Realtime

<img src="https://raw.githubusercontent.com/Medill-East/IMGStorage/master/img/PicGo-Github-PicBed/20210709115545.png" alt="Goal: Highly Complex 3D Scenes in Realtime" style="zoom:33%;" />

# Graphics Pipeline Implementation: GPUs

<img src="https://raw.githubusercontent.com/Medill-East/IMGStorage/master/img/PicGo-Github-PicBed/20210709115704.png" alt="Graphics Pipeline Implementation: GPUs" style="zoom:33%;" />

- 实现
- 三角形怎么光栅化
- 如何投影
- ...

    <img src="https://raw.githubusercontent.com/Medill-East/IMGStorage/master/img/PicGo-Github-PicBed/20210709115812.png" alt="GPU" style="zoom:33%;" />

    - GPU：可以理解为高度并行化的处理器

> 以上为图形管线

---

# Texture Mapping 纹理映射

- Different Colors at different places

    <img src="https://p88.tr2.n0.cdn.getcloudapp.com/items/YEuARGkY/Image+2020-03-06+at+10.55.37.png?v=bcc81dcc9d56d81285227e584eea545d.png" alt="Different Colors at different places" style="zoom: 50%;" />

- 引入纹理映射的原因：在物体不同位置引入不同属性
    - 如漫反射属性
- 纹理和着色的区别：
    - 纹理：定义着色的时候各个不同点的属性 不希望每个点都以相同方式进行着色
- Surfaces are 2D

    <img src="https://p88.tr2.n0.cdn.getcloudapp.com/items/Z4u5olD6/Image+2020-03-06+at+10.57.18.png?v=4af3e8b64feaa103359e7f0bbbef350a.png" alt="Surfaces are 2D" style="zoom: 50%;" />

    - 每个三维物体的表面都是二维
    - 纹理：就是一张图 有一一对应关系
- Texture Applied to Surface

    <img src="https://raw.githubusercontent.com/Medill-East/IMGStorage/master/img/PicGo-Github-PicBed/20210709120336.png" alt="Texture Applied to Surface" style="zoom:33%;" />

- 如何把空间中的三角形映射到纹理上？
    - 美工/程序人工映射
    - 自动映射 parameterazation 参数化 很难
- Visualization of Texutre Coordinates

    <img src="https://raw.githubusercontent.com/Medill-East/IMGStorage/master/img/PicGo-Github-PicBed/20210709120613.png" alt="Visualization of Texutre Coordinates" style="zoom:33%;" />

- uv 纹理坐标系
    - 范围 0-1
- 可重复使用

    <img src="https://raw.githubusercontent.com/Medill-East/IMGStorage/master/img/PicGo-Github-PicBed/20210709120714.png" alt="Texture Applied to Surface" style="zoom:33%;" />

- Textures can be used multiple times

    <img src="https://raw.githubusercontent.com/Medill-East/IMGStorage/master/img/PicGo-Github-PicBed/20210709120757.png" alt="Textures can be used multiple times" style="zoom:33%;" />

    - 纹理设计得好就可以无缝衔接
    - tileable texture
    - Wang tiling

---

- next：知道三角形三个顶点 uv
如何知道三角形内部 uv - 插值

---