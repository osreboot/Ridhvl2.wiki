## 0. Introduction

An explanation of all methods available in [HvlStatics](https://github.com/osreboot/Ridhvl2/blob/master/src/com/osreboot/ridhvl2/HvlStatics.java). This page is designed to serve as a reference so users can get the most out of Ridhvl2. Learn how to configure static imports on [this page](https://github.com/osreboot/Ridhvl2/wiki/Eclipse-Workspace-Configuration#3-configuring-static-imports).

# Polygon
***
### _hvlQuad(float x, float y, float xl, float yl)_

Fetches an instance of `HvlPolygon` that corresponds to a right-angled quadrilateral (rectangle). In this case, the origin of the quad is centered in the upper-left corner (specified by arguments `x` and `y`). The arguments `xl` and `yl` represent the x-axis and y-axis lengths of the quad.

_NOTE: This method returns a reference to an unstable instance. It is designed to be used directly inside `hvlDraw` calls, and should not be used elsewhere._

<p align="center">
  <img src="https://github.com/osreboot/Ridhvl2-Wiki-Resources/blob/master/CheatSheet_hvlQuad.png">
</p>

<details><summary>Example Code</summary>
<p>

```java
...
@Override
public void update(float delta) {
	// draws a magenta quad with upper-left vertex @ (10, 10) and bottom-right vertex at (266, 266)
	hvlDraw(hvlQuad(10, 10, 256, 256), hvlColor(1f, 0f, 1f));

	// draws a textured quad with upper-left vertex @ (0, 0) and bottom-right vertex at (1920, 1080)
	// (this is a common way to handle drawing backgrounds)
	hvlDraw(hvlQuad(0, 0, 1920, 1080), hvlTexture(1));
}
...
```

</details>
<p>

***
### _hvlQuadc(float x, float y, float xl, float yl)_

Fetches an instance of `HvlPolygon` that corresponds to a right-angled quadrilateral (rectangle). In this case, the origin of the quad is centered in the middle of the quad (specified by arguments `x` and `y`). The arguments `xl` and `yl` represent the x-axis and y-axis lengths of the quad.

_NOTE: This method returns a reference to an unstable instance. It is designed to be used directly inside `hvlDraw` calls, and should not be used elsewhere._

<p align="center">
  <img src="https://github.com/osreboot/Ridhvl2-Wiki-Resources/blob/master/CheatSheet_hvlQuadc.png">
</p>

<details><summary>Example Code</summary>
<p>

```java
...
@Override
public void update(float delta) {
	// draws a green quad with upper-left vertex @ (72, 72) and bottom-right vertex at (328, 328)
	hvlDraw(hvlQuadc(200, 200, 256, 256), hvlColor(0f, 1f, 0f));

	// draws a textured quad with upper-left vertex @ (myPlayer.x-32, myPlayer.y-32) and bottom-right vertex at (myPlayer.x+32, myPlayer.y+32)
	// (assuming myPlayer is a HvlCoord)
	hvlDraw(hvlQuadc(myPlayer.x, myPlayer.y, 64, 64), hvlTexture(2));
}
...
```

</details>
<p>

***
# Painter
***
### _hvlColor(float rArg, float gArg, float bArg)_
***
### _hvlColor(float rArg, float gArg, float bArg, float aArg)_
***
### _hvlColor(float vArg, float aArg)_
***
### _hvlDraw(HvlPolygon polygonArg, Color colorArg)_
***
### _hvlDraw(HvlPolygon polygonArg, Texture textureArg)_
***
### _hvlTranslate(float xArg, float yArg, HvlAction.A0 actionArg)_
***
### _hvlRotate(float xArg, float yArg, float degreesArg, HvlAction.A0 actionArg)_
***
# Loader
***
### _hvlLoad(String pathArg)_
***
### _hvlTexture(int indexArg)_
***