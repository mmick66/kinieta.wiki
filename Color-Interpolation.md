The code below will interpolate the `backgroundColor` attribute of a `UIView` to the system `.red`

```swift
aView.move(to: ["bg": UIColor.red])
```

There is however an issue related with color interpolation which has been the subject of interse scientific study, and although we are not going to get into any details it is important to scratch the surface.

## Color Spaces

Colours need to be expressed numerically so as to be stored inside a computer's memory and manipulated. The most common way is to split them in 3 components that when added in various measures can create the entire visible spectrum. The best know split is between Red, Green, Blue, which forms the RGB model. This is also the most native model as it is the way computer screens display colours, by lighting tiny lights of red, green and blue packed next to each other, one set for every pixel. 

Other models have other dimensions like HSB has a hue, a saturation and a brightness component. They are called colour spaces for a reason, and that is because they express colours as points in a 3D space, where each component is a coordinate. 

Interpolating between colours is effectively moving from one point to another in a given colour space and displaying any number of intermediary colours that happen to be in the way. Every model has colours plotted differently and interpolating can have unexpected results. 

## HLC to the Rescue