---
title: GAMES101-5 20200225 20210706 07 Rasterization 1 (Triangles)
top: false
cover: false
img: https://raw.githubusercontent.com/Medill-East/IMGStorage/master/img/PicGo-Github-PicBed/20210707122155.png
toc: true
mathjax: true
date: 2021-07-16 07:58:45
password:
summary: Perspective Projection, What’s after MVP, Canonical Cube to Screen, Rsterizing Triangles into Pixels, Rasterization - Drawing to Raster Displays, A simple approach - sampling.
tags: ComputerGraphics
categories: Study-CS-CG

---

# 5 20200225 / 20210706/07 Rasterization 1 (Triangles)



### Perspective Projection

<img src="https://raw.githubusercontent.com/Medill-East/IMGStorage/master/img/PicGo-Github-PicBed/20210706094119.png" alt="Perspective Projection" style="zoom:50%;" />

- 红线夹角（field-of-view, FOY）：垂直可视角度
- How to convert from fovY and aspect to l,r,b,t?

    <img src="https://raw.githubusercontent.com/Medill-East/IMGStorage/master/img/PicGo-Github-PicBed/20210706094725.png" alt="How to convert from fovY and aspect to l,r,b,t?" style="zoom:50%;" />

### What's after MVP?

- Model transformation (placing objects)
- View transformation (placing camera)
- Projection transformation
    - Orthographic projection (cuboid to “canonical” cube $[-1, 1]^3$)
    - Perspective projection (frustum to “canonical” cube)
- Canonical Cube to Screen （画在屏幕上）

### Canonical Cube to Screen

<img src="https://raw.githubusercontent.com/Medill-East/IMGStorage/master/img/PicGo-Github-PicBed/20210707113705.png" alt="Canonical Cube to Screen" style="zoom:50%;" />

- What is a screen?
    - An array of pixels
    - Size of the array: resolution
    - A typical kind of raster display
- Raster (光栅) == screen in German
    - Rasterize == drawing onto the screen
- Pixel (FYl short for “picture element”)
    - For now: A pixel is a little square with uniform color
    - Color is a mixture of (red, green, blue)
- Defining the screen space
    - Slightly different from the "tiger book"

        <img src="https://raw.githubusercontent.com/Medill-East/IMGStorage/master/img/PicGo-Github-PicBed/20210707113221.png" alt="Canonical Cube to Screen - Defining the screen space" style="zoom:50%;" />

    - 像素覆盖屏幕空间（宽 * 高）

        <img src="https://raw.githubusercontent.com/Medill-East/IMGStorage/master/img/PicGo-Github-PicBed/20210707113531.png" alt="Canonical Cube to Screen - Transform in xy plane" style="zoom:50%;" />

- Irrelevant to z
- Transform in xy plane: $[-1: 1]^2$ to [o, width] x [o, height]
- Viewport transform matrix: 视口变换
    - 先把 $[-1, 1]^2$ 映射到 $[0,width] x [0, height]$
    - 再把屏幕中心左下角定义到原点 所以有平移变换
    - 忽略 z 轴

# Rasterizing Triangles into Pixels 光栅化

- Drawing machine
    - CNC Sharpie Drawing Machine

    <img src="https://raw.githubusercontent.com/Medill-East/IMGStorage/master/img/PicGo-Github-PicBed/20210713171942.png" alt="CNC Sharpie Drawing Machine" style="zoom: 33%;" />

    - Laser Cutters

    <img src="https://raw.githubusercontent.com/Medill-East/IMGStorage/master/img/PicGo-Github-PicBed/20210713170022.png" alt="Laser Cutters" style="zoom: 33%;" />

## Different Raster Displays

- Oscilloscope 示波器

    <img src="https://raw.githubusercontent.com/Medill-East/IMGStorage/master/img/PicGo-Github-PicBed/20210713170200.png" alt="Oscilloscope" style="zoom: 33%;" />

### 示波器成像原理 - Cathode Ray Tube (CRT) 阴极射线管

<img src="https://raw.githubusercontent.com/Medill-East/IMGStorage/master/img/PicGo-Github-PicBed/20210707114713.png" alt="Cathode Ray Tube (CRT) 阴极射线管" style="zoom: 33%;" />

<img src="https://raw.githubusercontent.com/Medill-East/IMGStorage/master/img/PicGo-Github-PicBed/20210713170311.png" alt="Cathode Ray Tube (CRT) - Television" style="zoom: 25%;" />

- 隔行扫描 （利用视觉暂留效应）高速运动画面会造成严重画面撕裂

### Frame Buffer: Memory for a Raster Display

<img src="https://raw.githubusercontent.com/Medill-East/IMGStorage/master/img/PicGo-Github-PicBed/20210707120919.png" alt="Frame Buffer: Memory for a Raster Display" style="zoom:50%;" />

### Flat Panel Displays

- LCD (liquid Crystal Display) Pixel

    <img src="https://raw.githubusercontent.com/Medill-East/IMGStorage/master/img/PicGo-Github-PicBed/20210707121123.png" alt="LCD (liquid Crystal Display) Pixel" style="zoom:50%;" />

    - Principle: block or transmit light by twisting polarization
    - Illumination from backlight (e.g. fluorescent or LED)
    - Intermediate intensity levels by partial twist
- OLED
- LED Array Display 发光二极管

    <img src="https://raw.githubusercontent.com/Medill-East/IMGStorage/master/img/PicGo-Github-PicBed/20210707121229.png" alt="LED Array Display 发光二极管" style="zoom:50%;" />

- Electrophoretic (Electronic Ink) Display

    <img src="https://raw.githubusercontent.com/Medill-East/IMGStorage/master/img/PicGo-Github-PicBed/20210707121242.png" alt="Electrophoretic (Electronic Ink) Display" style="zoom:50%;" />

    - 问题
        - 刷新率比较低（肉眼可见）

# Rasterization: Drawing to Raster Displays

## Triangles - Fundamental Shape Primitives

- Why triangles?
    - Most basic polygon
    - Break up other polygons 其他多边形可被拆为三角形
- Unique properties
    - Guaranteed to be planar 三角形内部一定在同一平面
    - Well-defined interior 内外定义清晰
    - Well-defined method for interpolating values at vertices over triangle (barycentric interpolation) 定义三个顶点属性后 可以根据位置方便地插值
- What Pixel Values Approximate a Triangle

    <img src="https://raw.githubusercontent.com/Medill-East/IMGStorage/master/img/PicGo-Github-PicBed/20210707121757.png" alt="What Pixel Values Approximate a Triangle" style="zoom:50%;" />

# A simple approach - sampling

## Sampling a Function

- definition
    - Evaluating a function at a point is sampling.
    We can discretize a function by sampling.
    采样就是把函数离散化的过程

```
for (int x = 0; x < xmax; ++x;
output [x] = f(x);
```

- Sampling is a core idea in graphics.
We sample time (1D), area (2D), direction (2D), volume (3D) ...

## 看给定点像素中心是否在三角形内

<img src="https://raw.githubusercontent.com/Medill-East/IMGStorage/master/img/PicGo-Github-PicBed/20210707122155.png" alt="Rasterization As 2D Sampling" style="zoom: 33%;" />

<img src="https://raw.githubusercontent.com/Medill-East/IMGStorage/master/img/PicGo-Github-PicBed/20210707122204.png" alt="Sample if Each Pixel Center Is Inside Triangle" style="zoom: 33%;" />

<img src="https://raw.githubusercontent.com/Medill-East/IMGStorage/master/img/PicGo-Github-PicBed/20210707122216.png" alt="Sample if Each Pixel Center Is Inside Triangle cont." style="zoom: 33%;" />

<img src="https://raw.githubusercontent.com/Medill-East/IMGStorage/master/img/PicGo-Github-PicBed/20210707122225.png" alt="Define Binary Function" style="zoom: 33%;" />

<img src="https://raw.githubusercontent.com/Medill-East/IMGStorage/master/img/PicGo-Github-PicBed/20210707122234.png" alt="Rasterization = Sampling A 2D Indicator Function" style="zoom: 33%;" />

<img src="https://raw.githubusercontent.com/Medill-East/IMGStorage/master/img/PicGo-Github-PicBed/20210707122337.png" alt="Recall: Sample Location" style="zoom: 33%;" />

<img src="https://raw.githubusercontent.com/Medill-East/IMGStorage/master/img/PicGo-Github-PicBed/20210707122357.png" alt="Evaluating inside" style="zoom: 33%;" />

- 方法：叉乘

    <img src="https://raw.githubusercontent.com/Medill-East/IMGStorage/master/img/PicGo-Github-PicBed/20210707122408.png" alt="方法：叉乘" style="zoom: 33%;" />

## Edge Cases

- 不作处理
- 都做特殊处理

    <img src="https://raw.githubusercontent.com/Medill-East/IMGStorage/master/img/PicGo-Github-PicBed/20210707122603.png" alt="Edge Cases" style="zoom: 33%;" />

## Cheking all pixels on the screen

- 包围盒 Axis-aligned bounding box AABB

    <img src="https://raw.githubusercontent.com/Medill-East/IMGStorage/master/img/PicGo-Github-PicBed/20210707122729.png" alt="Cheking all pixels on the screen" style="zoom: 33%;" />

- Incremental Triangle Traversal

    <img src="https://raw.githubusercontent.com/Medill-East/IMGStorage/master/img/PicGo-Github-PicBed/20210707122833.png" alt="Incremental Triangle Traversal" style="zoom: 33%;" />

    - 适用于细长型三角形（像素少，但 bounding box 大）

# 实际案例

- Real LCD Screen Pixel (Closeup)

    <img src="https://raw.githubusercontent.com/Medill-East/IMGStorage/master/img/PicGo-Github-PicBed/20210707122958.png" alt="Real LCD Screen Pixel (Closeup)" style="zoom: 33%;" />

- Bayer pattern（右方）
    - 绿色的点比其他的多（红蓝几乎相等）
    - 因为人眼对绿色更敏感
- Aside: What about other display methods

    <img src="https://raw.githubusercontent.com/Medill-East/IMGStorage/master/img/PicGo-Github-PicBed/20210707123414.png" alt="Aside: What about other display methods" style="zoom: 33%;" />

- Assume display pixels emit square of light

    <img src="https://raw.githubusercontent.com/Medill-East/IMGStorage/master/img/PicGo-Github-PicBed/20210707123721.png" alt="Assume display pixels emit square of light" style="zoom: 33%;" />

    <img src="https://raw.githubusercontent.com/Medill-East/IMGStorage/master/img/PicGo-Github-PicBed/20210707123823.png" alt="The Display Physically Emits This Signal" style="zoom: 33%;" />

    <img src="https://raw.githubusercontent.com/Medill-East/IMGStorage/master/img/PicGo-Github-PicBed/20210707123843.png" alt="Compare: The Continous Triangle Function" style="zoom: 33%;" />

- question
    - 锯齿
        - 原因：采样率不够高
        - 解决：next