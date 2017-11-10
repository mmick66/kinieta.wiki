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

Above we see that pure colors work well but blended ones don't to create a good mix as **we did not expect the middle of dark green and violet to be gray!** This will never affect the beginning and end colors of the interpolation of course but the mid points might be disappointing as they might contain little to no chroma value.

## HCL to the Rescue

Interpolating in different color spaces will have different results as we will be passing from whatever colors happen to lie in between our start and end values in the given space. The creation of a color space is a scientific process as mathematical transformations of one space to another need to be created in combination with both the properties of light and the human visual system. So, long story short, we are not going to be creating our own color space any time soon. There are however spaces which are optimised not for the physics of light but for the subjective perception of color. One such space is the Hue-Chroma-Luminance (HCL) color space. Have a look at the compariston between RGB and HCL below.


<p align="center"> 
  <img src="https://github.com/mmick66/kinieta/blob/master/Assets/gradient_ios.png">
</p>


The transformation from RGB to HCL and back to RGB is costly but the results are very satisfying. The problem with HCL is that it is computationally expensive to use, as an RGB value needs to pass through a number of transformations until it is expressed in HCL and then back from that to RGB. An interesting strategy therefore is to use HLC in order to generate intermediate colors that will then be interpolated in native RGB space.
 
The engine offers all 3 options as held in a static variable `Defaults.ColorInterpolation.Method` accepting an enum: 

```swift
enum ColorInterpolationMethod {
    case Pure(space: UIColor.Components.Space)
    case RGB_HLC_Assisted
}
```

Use it by passing it in the AppDelegate or root controller:

```swift
Defaults.ColorInterpolation.Method = .Pure(.RGB)
```

The code above will provide for a standard RGB interpolation

```swift
Defaults.ColorInterpolation.Method = .Pure(.HCL)
```

while this will use HCL which should take up more resources. Finally

```swift
Defaults.ColorInterpolation.Method = .RGB_HLC_Assisted
```

should be the best of both worlds. 

## Futher Reading

I also wrote an article about this subject at [blog.karmadust.com](http://blog.karmadust.com/interpolating-uicolors/)

There is also this great articles from which I drew the most information presented here:
[The Secrets of Colour Interpolation](https://www.alanzucconi.com/2016/01/06/colour-interpolation/)
