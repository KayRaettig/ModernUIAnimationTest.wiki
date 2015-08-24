#AnimationBehavior - Parameters

The following parameters are available to customize the animation experience:

* **InAnimation**  
If defined, states that an in-animation is performed. The enum contains four values that allow ypu to specify the direction in which the control should be moved when animated.  
If omitted, no moving is performed.

* **OutAnimation**  
If defined, states that an out-animation is performed. The enum contains four values that allow ypu to specify the direction in which the control should be moved when animated.  
If omitted, no moving is performed.

* **AnimationTimeMS**  
The time, all animations shall take in milliseconds.
Default value is 500 (half a second).

* **EasingFunction**  
The function used to speed up the animation based on mathematical algorithms.  
See [[the MSDN page on easing functions|https://msdn.microsoft.com/en-us/library/vstudio/ee308751%28v=vs.100%29.aspx]] for further information.