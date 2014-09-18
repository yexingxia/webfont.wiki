## Transition
![](http://cdn1.w3cplus.com/sites/default/files/transition-browers.png)
![](http://cdn.w3cplus.com/sites/default/files/transition-suji.png)

#### timing-function  
* [cubic-bezier](http://zh.wikipedia.org/wiki/%E8%B2%9D%E8%8C%B2%E6%9B%B2%E7%B7%9A)

#### [Animation properties list](http://www.w3.org/TR/css3-transitions/#properties-from-css-)  
width/height/color/spacing/margin/padding/tlbr/visible/[**clip**](https://developer.mozilla.org/en-US/docs/Web/CSS/clip)...

many browsers hardware accelerate animations that don't require repaints, namely opacity, 3D transforms and filters. Other browsers do things differently, but as Webkit is popular on mobile where these things matter most, it's worth noting this special case.

## Animation
![](http://cdn2.w3cplus.com/sites/default/files/animation-pro.png)

#### [animation-fill-mode](https://developer.mozilla.org/en-US/docs/Web/CSS/animation-fill-mode)
specifies how a CSS animation should apply styles to its target **before** and **after** it is executing
* none (initial)
* forwards  =>  The target will retain the computed values set by the last keyframe encountered during execution, depends on animation-direction and animation-iteration-count  
* backwards  =>  The animation will apply the values defined in the first relevant keyframe as soon as it is applied to the target, and retain this during the animation-delay period,  depends on animation-direction
* both  =>  The animation will follow the rules for both forwards and backwards, thus extending the animation properties in both directions

#### [animation-play-state](https://developer.mozilla.org/en-US/docs/Web/CSS/animation-play-state)

## Resources
* 大家来补充
* [animate.css](http://daneden.github.io/animate.css/)
* [css shake](http://elrumordelaluz.github.io/csshake/)

## Demo  
* 大家来补充
* [transition](http://jsfiddle.net/lyx551006/d8xw7qv6/1/) & [animation](http://jsfiddle.net/lyx551006/07ttfpLg/4/)  @wmf