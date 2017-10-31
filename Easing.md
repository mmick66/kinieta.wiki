Every move can be smoothed by calling one of the 3 easing functions and pass:

```swift
// When no curve is passed `.Quad` is used
aView.move(to: ["x": 250, "y": 500], during: 0.5).easeIn()

// Ease at start, end and both ends respectively
aView.move(to: ["x": 250, "y": 500], during: 0.5).easeIn(.Cubic)
aView.move(to: ["x": 250, "y": 500], during: 0.5).easeOut(.Cubic)
aView.move(to: ["x": 250, "y": 500], during: 0.5).easeInOut(.Cubic)
```

The single argument passed provides the easing functions to be used, `.Quad` being the default. 

## Bezier Curves 

All easing is based on Bezier curves, which are 3rd degree functions defined by 4 points. The first and last are assigned by definition to be (0, 0) and (1, 1) while the other 2 define the curve's shape by forcing it to interpolate smoothly between them. 

![Bezier Curve](https://github.com/mmick66/kinieta/blob/master/Assets/Bezier1.png)

A more in depth explanation together with some of the source code is provided [here](http://blog.karmadust.com/bezier-curves/).

The types provided are:

```swift
enum Types {
    case Sine
    case Quad
    case Cubic
    case Quart
    case Quint
    case Expo
    case Back 
    case Custom(Bezier)
}
 ```
 
And can be visualised [here](http://easings.net/).
The last type `.Custom` will capture a custom Bezier curve and use that as an easing function. A 3rd degree (or cubic) Bezier curve is composed of 4 points called control points. The first and last is by convetion (0.0, 0.0) and (1.0, 1.0) while the other 2 define the curvature. You will not have to figure out these numbers by hand of course as they are useful tools throughout the web to help with that, [cubic-bezier](http://cubic-bezier.com/) being one of them. 

For example, for a very fast start and sudden slow down animation I used [this curve](http://cubic-bezier.com/#.16,.73,.89,.24) as taken from the site, and plugged the numbers in a Bezier instance:

```swift
let myBezier = Bezier(0.16, 0.73, 0.89, 0.24)
aView.move(to: ["x": 250, "y": 500], during: 1.0).easeInOut(.Custom(myBezier))
 ```
 
 ![Move with Custom Ease](https://github.com/mmick66/kinieta/blob/master/Assets/move.easeInOut.Custom.gif)
 
 All the curves passed are **prebaked** into tables for fast resolution!