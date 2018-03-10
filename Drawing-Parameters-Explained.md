![](https://raw.githubusercontent.com/hanzhi713/Flowers-Curve/master/docs/terms.png)

# Drawing Direction
Initially I mistakenly coded the drawer in a way that the rotational directions of the inner circle and the dots are inconsistent. My original mistake made the "petals" pointing inward. I fixed this bug on Feb. 21st, but I keep an option that can replicate my previous mistake. 

| Normal direction | Reverse direction |
| ---- | ---- |
| ![](https://raw.githubusercontent.com/hanzhi713/Flowers-Curve/master/docs/normal-direction.png) | ![](https://raw.githubusercontent.com/hanzhi713/Flowers-Curve/master/docs/reverse-direction.png) |

Note that all pictures afterwards were drawn with direction reversed (as the result of my previous mistake). 

# Dot Distance
Dot distance affects how broad the pattern is.

| Short distance | Long distance |
| ---- | ---- |
| ![](https://raw.githubusercontent.com/hanzhi713/Flowers-Curve/master/docs/flowers-curve-narrow.png) | ![](https://raw.githubusercontent.com/hanzhi713/Flowers-Curve/master/docs/flowers-curve-broad.png) |

# Dot Rotation
Dot rotation affects the angular distance between curves

| Blue dot rotation: 150° <br/> Green dot rotation: 115° | Blue dot rotation: 150° <br/> Green dot rotation: 150° |
| ---- | ---- |
| ![](https://raw.githubusercontent.com/hanzhi713/Flowers-Curve/master/docs/flowers-curve-rot-115.png) | ![](https://raw.githubusercontent.com/hanzhi713/Flowers-Curve/master/docs/flowers-curve-rot-75.png) |

# Circle Radius
The size of the inner circle radius relative to the outer circle radius can significantly affect the pattern. Their greatest common divisor determines the density of the curves drawn. The following graphs were drawn using the same outer circle radius (the default value -- 300). 

| Radius: 120, gcd: 60 | Radius: 105, gcd: 15 | Radius: 110, gcd: 10 |
| ---- | ---- | ---- |
| ![](https://raw.githubusercontent.com/hanzhi713/Flowers-Curve/master/docs/flowers-curve-ir-120.png) | ![](https://raw.githubusercontent.com/hanzhi713/Flowers-Curve/master/docs/flowers-curve-ir-105.png) | ![](https://raw.githubusercontent.com/hanzhi713/Flowers-Curve/master/docs/flowers-curve-ir-110.png) |

Mathematically, if **_r<sub>o</sub>_** is the outer circle radius, **_r<sub>i</sub>_** is the inner circle radius, and **_R_** is the radians which the inner circle must rotate through to complete the curve, then **_R_** can be found using the following formula

![](https://raw.githubusercontent.com/hanzhi713/Flowers-Curve/master/docs/equ.png)

where gcd means the greatest common divisor.

This implies that the greater the greatest common factor between the outer and inner circle radius, the shorter the path which the inner circle will rotate through will be.

Besides, you can enter either a positive or a negative number for the inner circle radius parameter. If it's positive, then the final pattern produced will be a hypotrochoid, otherwise an epitrochoid will be drawn. The following graphs were drawn using 140 as the outer circle radius. 

| Inner circle radius: 60 <br/> Drawing direction: normal | Inner circle radius: -60 <br/> Drawing direction: normal |
| ---- | ---- |
| ![](https://raw.githubusercontent.com/hanzhi713/Flowers-Curve/master/docs/flowers-curve-140-60-normal.gif) | ![](https://raw.githubusercontent.com/hanzhi713/Flowers-Curve/master/docs/flowers-curve-140--60-normal.gif) |

| Inner circle radius: 60 <br/> Drawing direction: reversed | Inner circle radius: -60 <br/> Drawing direction: reversed |
| ---- | ---- |
| ![](https://raw.githubusercontent.com/hanzhi713/Flowers-Curve/master/docs/flowers-curve-140-60-reversed.gif) | ![](https://raw.githubusercontent.com/hanzhi713/Flowers-Curve/master/docs/flowers-curve-140-60-reversed.gif) |

# Completeness
When the gcd between the outer and inner circle radius is small, the drawing may become complicated and less clear (the left figure). In such cases, you may consider to reduce the "completeness" parameter. 

| Completeness: 1 | Completeness: 0.114 |
| ---- | ---- |
| ![](https://raw.githubusercontent.com/hanzhi713/Flowers-Curve/master/docs/flowers-curve-completeness-1.png) | ![](https://raw.githubusercontent.com/hanzhi713/Flowers-Curve/master/docs/flowers-curve-completeness-0.111.png) |

# Drawing Step
Drawing step affects the quality of the drawing. The smaller the step, the better the quality of the drawing will be, but the cost is the drawing time. Normally, the default drawing step (0.005) is sufficient. If you find that lines become dotted, then you should consider to reduce this parameter. 

| Try to reduce step | Good |
| ---- | ---- |
| ![](https://raw.githubusercontent.com/hanzhi713/Flowers-Curve/master/docs/dotted.PNG) | ![](https://raw.githubusercontent.com/hanzhi713/Flowers-Curve/master/docs/solid.PNG) |

