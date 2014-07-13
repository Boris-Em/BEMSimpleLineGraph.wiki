The graph can be animated when drawn thanks to the `animationGraphEntranceSpeed` property. It is a CGFloat which value indicates the time in seconds of the entrance animation.  
If its value is set to 0, the animation will be deactivated.  
The default value of `animationGraphEntranceSpeed` is 1.5, meaning that the animation drawing the graph will last for 1.5 seconds.

<p align="center"><img src="http://s24.postimg.org/6ezok4eud/Anim.gif"/></p>

The property `animationGraphStyle` controls the type of animation to be used. Here is a full list of the available styles:
* <b>BEMLineAnimationDraw</b> (Default)
* <b>BEMLineAnimationFade</b>
* <b>BEMLineAnimationNone</b>