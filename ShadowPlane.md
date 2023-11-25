**Package:** [`com.zedalpha.shadowgadgets.view`][view]

The library's main limitation is inherent to its technique, which was chosen
because it allows the fix to be externally applied to any `View` without having
to modify it or its existing setup. That method is basically to disable the
target's built-in shadow, then to draw a clipped copy in its parent's overlay.
Since the shadow is essentially pulled out of the normal draw routine, it's
possible to end up with a different kind of artifact than that which this is
meant to be fixing.

<p align="center">
<img
src="https://github.com/zed-alpha/shadow-gadgets/blob/master/images/plane_foreground_broken.png"
alt="Plain gray and translucent blue siblings demonstrate the possible defect."
width="25%" />
</p>

It is important to note that this is an issue only for siblings of the target.
`View`s in separate parent `ViewGroup`s have separate draws and won't interfere
with each other. Indeed, in some cases the most straightforward solution is to
simply wrap a target or sibling in another `ViewGroup`, like a plain old
`FrameLayout`. There are certainly cases where siblings must overlap, however,
hence this auxiliary property and its corresponding enum class.

## ShadowPlane

The [`ShadowPlane`][ShadowPlane] determines where exactly the shadow draw is
inserted into the hierarchy's routine.

```kotlin
enum class ShadowPlane { Foreground, Background, Inline }
```

This value is set on a target with another extension property,
[`View.shadowPlane`][shadowPlaneProperty], which can be modified at any time.

### Foreground plane

[`Foreground`][Foreground] draws in the overlay of the target's parent
`ViewGroup`, after all of its children. It is the default, partly because it was
the original solution, but mainly because it's straightforward to understand and
employ, and it has the fewest restrictions to use out of the box.

Aside from the library's main clip function, shadows in this plane will be
clipped by the hierarchy's overall draw routine in the same way that its
target `View` is clipped. That is, if the target is clipped to its parent's
bounds because the parent's parent (the grandparent) has `clipChildren` set
to `true`, then the shadow will be clipped there as well. If the grandparent has
that set to `false`, the shadow will show out of bounds along with the target.
In other words, it looks correct.

### Background plane

The [`Background`][Background] plane draws behind the parent's content,
immediately after its background drawable. All shadows in this plane are always
clipped to the parent's bounds – even if the target itself is not – because they
are projected onto the parent's background region, right before its child draw
routine. In other words, a target that sticks out beyond its parent's bounds
will be missing its shadow in the out-of-bounds region.

To be able to draw these shadows here, the parent `ViewGroup` itself must have a
non-null background. If it does not have one at the time that such a shadow is
added, a special library `object` is set automatically. For efficiency, this is
the only time it is checked, so you should not set the parent's background to
specifically `null` any time it has `Background` shadows active. Any other
non-null value is perfectly fine, but otherwise, the clipped shadows in this
plane may end up drawing on the wrong background, possibly disappearing
completely.

It should be noted that this plane has a problem similar to `Foreground`'s
issue. If a target with a `Background` shadow overlaps a sibling with a lower
elevation, that sibling will end up drawing over the library shadow.

<p align="center">
<img
src="https://github.com/zed-alpha/shadow-gadgets/blob/master/images/plane_background_broken.png"
alt="A target's Background shadow disappears behind its sibling with a lower elevation."
width="25%" />
</p>

### Inline plane

The last and newest type, [`Inline`][Inline], is drawn right along with the
target itself. It is most similar in behavior and appearance to the regular
shadows, but it has some additional requirements and caveats, which is why it's
not the default option.

<p align="center">
<img
src="https://github.com/zed-alpha/shadow-gadgets/blob/master/images/plane_inline.png"
alt="A target with an Inline shadow drawing correctly between two siblings."
width="25%" />
</p>

If an `Inline` shadow is on a target that's inside a regular `ViewGroup` parent,
then the parent and target both require certain clip settings. If you're unable
to ensure those settings, then a custom library `ViewGroup` would be required in
order for shadows to function in this plane.

#### Non-library parents

Since it's drawn along with the target `View` itself, an `Inline` shadow will
work inside non-library parent `ViewGroup`s only if the target `View` is not
being clipped by anything else. Specifically:

+ The parent `ViewGroup` must have `clipChildren` set to `false`. The default
  value is `true`, so this has to be set manually in pretty much any
  `ViewGroup`.

+ The target `View` itself must have `clipToOutline` set to `false`, which is
  the default value for the `View` class, but certain subclasses enable it
  internally; e.g., `CardView` and its variants.

If either of those is `true` when the shadow is created, its draw is disabled,
since it would be mostly or completely invisible, which is the main reason that
`Inline` is not the default. There is a rather explicit debug warning log,
though, if one of these shadows is used in such a setup.

Due to variations in the underlying graphics stuff between Android versions,
`Inline` shadows in non-library parents on API levels 24 through 28 (Nougat,
Oreo, and Pie) are always clipped to the parent's bounds. This is because even
plain black shadows on those versions require a compositing layer in order to
properly draw here. The ramifications of this are covered in the [Performance
and overhead][PerformanceOverhead] section for color compat.

#### Library parents

If an `Inline` shadow is on a target that is a child of one of the library's
[`ShadowsViewGroup`][ShadowsViewGroup]s (and, for now, the
[`ClippedShadowsViewGroup`][ClippedShadowsViewGroup]s), the `clipChildren` and
`clipToOutline` settings are not necessary, as the draw can be handed off to the
parent where it's inserted before those child clip operations happen.

However, to be able to insert these draws between children, `ShadowsViewGroup`s
have to manually reorder the child draws, which adds a tiny bit of overhead and
prevents some of the low-level optimizations that hardware-acceleration brought
in the first place. This special behavior simply offers another possible fix
option for particular setups and requirements.

By default, the Regular `ShadowsViewGroup`s will automatically take over any
child `Inline` shadow draw; the Recycling groups do not. The
`ignoreInlineChildShadows` property and corresponding XML attribute are
available to change those defaults, but only before the group first attaches to
the hierarchy, as explained in the ViewGroups [Behavior][ViewGroupsBehavior]
section. If a `ShadowsViewGroup` has `ignoreInlineChildShadows` set to `true`,
it acts like a non-library parent and requires the `clipChildren` and
`clipToOutline` settings mentioned.

## Examples

The demo app has [a page][PlaneTopic] that shows all three planes in use in
both an interactive and a static setup.


  [view]:https://zed-alpha.github.io/shadow-gadgets/view/com.zedalpha.shadowgadgets.view/index.html

  [ShadowPlane]:https://zed-alpha.github.io/shadow-gadgets/view/com.zedalpha.shadowgadgets.view/-shadow-plane/index.html

  [shadowPlaneProperty]:https://zed-alpha.github.io/shadow-gadgets/view/com.zedalpha.shadowgadgets.view/shadow-plane.html

  [Foreground]:https://zed-alpha.github.io/shadow-gadgets/view/com.zedalpha.shadowgadgets.view/-shadow-plane/-foreground/index.html

  [Background]:https://zed-alpha.github.io/shadow-gadgets/view/com.zedalpha.shadowgadgets.view/-shadow-plane/-background/index.html

  [Inline]:https://zed-alpha.github.io/shadow-gadgets/view/com.zedalpha.shadowgadgets.view/-shadow-plane/-inline/index.html

  [PerformanceOverhead]:Color-compat#performance-and-overhead

  [ShadowsViewGroup]:https://zed-alpha.github.io/shadow-gadgets/view/com.zedalpha.shadowgadgets.view.viewgroup/-shadows-view-group/index.html

  [ClippedShadowsViewGroup]:https://zed-alpha.github.io/shadow-gadgets/view/com.zedalpha.shadowgadgets.view.viewgroup/-clipped-shadows-view-group/index.html

  [ViewGroupsBehavior]:ViewGroups#behavior

  [PlaneTopic]:../blob/master/demo/src/main/java/com/zedalpha/shadowgadgets/demo/topic/PlaneTopic.kt