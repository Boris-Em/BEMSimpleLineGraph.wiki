Graphs with <b>BEMSimpleLineGraph</b> are drawn with an animation by default.

<p align="center"><img src="http://s24.postimg.org/6ezok4eud/Anim.gif"/></p>

###Animation Speed
The `animationGraphEntranceSpeed` property is a CGFloat which value indicates the time in seconds of the entrance animation.  
Its default value is 1.5, meaning that the animation drawing the graph will last for 1.5 seconds.

```Objective-C
self.myGrpah.animationGraphEntranceSpeed = 1.5;
```

###Animation Style
The property `animationGraphStyle` controls the type of animation to be used. Here is a full list of the available styles:
* <b>BEMLineAnimationDraw</b> (Default)
* <b>BEMLineAnimationFade</b>
* <b>BEMLineAnimationNone</b>