To animate the `colorBackground` property of a `UIView`, we can use:

```swift
square.move(to: ["bg": UIColor.red], during: 1.0).easeInOut()
```

This will move from whatever color the view currently has as a background to the system's `.red`. There is however one problem that needs investigation if we are going to provide the best quality animations.

## Color Spaces

Like anything else, colors need to be expressed numerically if they are to be stored inside a computer's memory and manipulated through code. The way it is done is by breaking each color appart into components, each represented by a value. Every one of these components can be though of as a dimension in and n-dimensional space, called a color space. Since most color spaces use 3 components to express colors, they are always 3D spaces which helps a lot with visualisation. One such example is red, green and blue (RGB) color space, visualised below:

<p align="center"> 
  <img src="https://github.com/mmick66/kinieta/blob/master/Assets/RGB_color_solid_cube.png">
</p>

RGB is the most native of color spaces since it captures the way computer screen synthesise colors by using three tiny spot lights, one red one blue and one green on every pixel!

## The Problem with RGB

Although RGB is found on all platforms and will always provide a common language between languages, operating systems and data interchange formats, it is not without limitations. One such problem occurs in our case when we try to interpolate between values. What happens when we break a color in three parts R, G and B and interpolate each separately with the standard interpolation equation:

<p align="center"> 
  <img src="https://github.com/mmick66/kinieta/blob/master/Assets/Interpolatio_Equation.png">
</p>

is that we are moving linearly within the RGB cube. This might not have the results we want as we will pass from points that do not always represent what we as humans would consider the middle of the two colors. An illustration might help to clarify

<p align="center"> 
  <img src="https://github.com/mmick66/kinieta/blob/master/Assets/RGB_Interpolation.jpg">
</p>

Above we see that pure colors work well but blended ones don't to create a good mix. This will not affect the beginning and end colors of course but the mid points might be disappointing as they might contain little to no chroma value (ie. being boring grays)