![](/hanzhi713/Flowers-Curve/blob/master/docs/terms.png?raw=true)

# Dot Distance
Dot distance affects how broad the pattern is.

| Short distance | Long distance |
| ---- | ---- |
| ![](https://raw.githubusercontent.com/hanzhi713/Flowers-Curve/master/docs/flowers-curve-narrow.png) | ![](https://raw.githubusercontent.com/hanzhi713/Flowers-Curve/master/docs/flowers-curve-broad.png) |

# Circle Radius
Usually, there's no need to change the outer circle radius as the canvas size is limited to 640x640 pixels. However, the inner circle radius can significantly affect the pattern. The following graphs were drawn using the same outer circle radius (the default value -- 300). 

| radius 120 | radius 110 | radius 105 |
| ---- | ---- | ---- |
| ![](https://raw.githubusercontent.com/hanzhi713/Flowers-Curve/master/docs/flowers-curve-ir-120.png) | ![](https://raw.githubusercontent.com/hanzhi713/Flowers-Curve/master/docs/flowers-curve-ir-110.png) | ![](https://raw.githubusercontent.com/hanzhi713/Flowers-Curve/master/docs/flowers-curve-ir-105.png)

# Drawing Step
Drawing step affects the quality of the drawing. The smaller the step, the better the quality of the drawing and the longer the drawing time. Normally, the default drawing step is sufficient. If you find that lines become dotted, then you may consider to reduce this parameter. 

| Try to reduce step | Good |
| ---- | ---- |
| ![](/hanzhi713/Flowers-Curve/blob/master/docs/dotted.PNG?raw=true) | ![](/hanzhi713/Flowers-Curve/blob/master/docs/solid.PNG?raw=true) |

# Completeness

