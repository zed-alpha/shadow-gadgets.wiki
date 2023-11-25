**Package:** [`com.zedalpha.shadowgadgets.view`][view]

Unfortunately, there are minor differences with some of the lower-level
graphics stuff only on API levels 24 through 28 (Nougat, Oreo, and Pie). In
certain situations, if a target's parent has a transformation applied to it, the
target's shadow's clip area could go out of sync. That is, if the parent is
being scaled for an animation, say, the target, as its child, is scaled too, and
sometimes the clip region won't line up anymore. This goes for transformations
applied to any other ancestor of the target, as well – e.g., the parent's
parent – since those would affect the parent's matrix.

<p align="center">
<img
src="https://github.com/zed-alpha/shadow-gadgets/blob/master/images/parent_matrix_defect.png"
alt="A misaligned clip region is shown in a parent scaled by an animation."
width="25%" />
</p>

This image shows a target with the clip fix active, inside a parent that's
scaled down by 5% in both directions. I've only been able to reliably
reproduce this issue on a Nougat 7.0 emulator, but it seems that it might be
possible on any version from 24 through 28, though I've not yet pinned down
exactly what causes it.

One way to mitigate it is to force the shadow draw to go through a layer, almost
like it's being composited for color compat, but without the tint filter. The
current method to do that is with another extension property,
[`forceShadowLayer`][forceShadowLayer].

```kotlin
var View.forceShadowLayer: Boolean
```

Note that this is a passive flag. That is, changing its value while a shadow is
active will not trigger an update to that shadow instance. This value should
be set at the very start. For example, I've amended the [Intro page
setup][IntroTopic] to enable that flag for those problematic versions.

Since I'm uncertain of the root cause, I can't point out any specifics to avoid
or ensure; all I can suggest is to test thoroughly if any clipped shadows are
to be used inside animated parents on those versions.


  [view]:https://zed-alpha.github.io/shadow-gadgets/view/com.zedalpha.shadowgadgets.view/index.html

  [forceShadowLayer]:https://zed-alpha.github.io/shadow-gadgets/view/com.zedalpha.shadowgadgets.view/force-shadow-layer.html

  [IntroTopic]:../blob/master/demo/src/main/java/com/zedalpha/shadowgadgets/demo/topic/IntroTopic.kt#L50