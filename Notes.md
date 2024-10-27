## Contents

- **Views**
  - [Clip fix alternative](#clip-fix-alternative)
  - [Invalidation caveat](#invalidation-caveat)
  - [ViewOutlineProvider caveat](#viewoutlineprovider-caveat)
  - [ProGuard/R8 issue with RecyclerView](#proguardr8-issue-with-recyclerview)
- **Compose**
  - [Clip fix alternative](#clip-fix-alternative-1)
  - [Color compat caveats](#color-compat-caveats)
- **General**
  - [Usage on root Views](#usage-on-root-views)
  - [Native color issue on Pie](#native-color-issue-on-pie)
  - [GitHub Issues](#github-issues)

## Views

### Clip fix alternative

If you need only the clip fix for `View`s in a simple static setup or two, you
might prefer to put something together from the core techniques demonstrated in
[this Stack Overflow answer][SOViewAnswer]. If that base solution is sufficient,
you probably don't want the overhead here.

### Invalidation caveat

The library's particular technique causes a target's parent `ViewGroup` to be
invalidated more that it normally would. For static shadows, it's just an extra
time or two when switched on or updated. For animated shadows, though, the
parent is invalidated on each step of the animation, no matter the type,
effectively defeating some of the optimizations that hardware acceleration
brings. Button presses, for example, aren't "free" when the button has an active
library shadow.

It's not great, but it's likely not a huge deal for most setups, especially
considering that many animations will cause the same invalidations anyway. The
app in the `demo` module has several different arrangements that translate and
rotate and such, so you can investigate the effects, if curious.

### ViewOutlineProvider caveat

In order to disable a target's inherent shadow, its `ViewOutlineProvider` is
wrapped in a custom implementation. This has the possibility of breaking
something if some function or component is expecting the `View` to have one of
the static platform implementations; i.e., `BACKGROUND`, `BOUNDS`, or
`PADDED_BOUNDS`. This shouldn't cause a fatal error or anything – it's no
different than anything else that uses a custom provider – but you might need to
rework some background drawables or the like.

Additionally, any user implementations of `ViewOutlineProvider` should be set 
before enabling library shadows, or at least before the target attaches to its
`Window`.

### ProGuard/R8 issue with RecyclerView

The Recycling `ShadowsViewGroup`s used to have specialized behavior that
optimizes shadow creation and disposal for rapid scrolling. At some point, I
figured out a way to apply that behavior to all `RecyclerView`s and
`AdapterView`s, whether they're `ShadowsViewGroup`s or not. At the time,
however, I overlooked the fact that this was creating an irremovable dependency
on `RecyclerView`. That is, `RecyclerView` is always referenced in the base
`view` functionalities, so it cannot be stripped by ProGuard/R8, even if you're
not using it anywhere. Whoops.

This can be corrected without a regression, but the possible solutions are
unwieldy and inelegant. Given that and the fact that `RecyclerView` usage is
rather ubiquitous these days, I've decided not to do anything about it
preemptively. If you do really, _really_ need that fixed, you can [file an
issue][NewIssue] for it, and I'll try to figure something out. Otherwise, it
might be easier to clone the repo and remove [the single relevant
reference][RecyclerViewRef] in the `ShadowSwitch` file.

## Compose

### Clip fix alternative

If you need only the clip fix in Compose for relatively simple setups, you might
prefer to try something like the stacked `Composable` solution demonstrated in
[this Stack Overflow answer][SOComposeAnswer]. If you're not concerned with
color compat or the convenience of `Modifier` extensions, you might be able to
avoid the overhead here with just some custom `Layout`s and wrapper functions.

### Color compat caveats

Compose's color compat is currently accomplished similarly to how it's handled
for `Inline` shadows on Views, meaning a separate compositing layer is required
for each shadow instance. Please refer to [the Performance and overhead
section][PerformanceOverhead] on the Color Compat wiki page.

Color compat here requires `@OptIn` for the time being, as work is still being
done internally to cut down on overhead. The public API is locked, however, and
the feature is as stable and robust as the clip.

## General

### Usage on root Views

The library's features can be used on `View`s at the root of their respective
hierarchies, but only with one specific configuration: using the `view` package
and its `Inline` plane, with the root's `clipToOutline` set to `false`.

If you plan to use this with an `Activity` or `Dialog`, be aware that their
`Window`s' styles usually set the decor (root) `View`'s `clipToOutline = true`,
so you'll likely have to disable that yourself. It can be done either through
the `android:windowClipToOutline` theme attribute, or in code through the
decor's `clipToOutline` or the `Window`'s `setClipToOutline()`.

Using color compat here requires that the root set `clipOutlineShadow = true` as
well, since color by itself requires the `Background` plane, but that doesn't
exist at the top of a hierarchy.

### Native color issue on Pie

The native ambient and spot shadow colors are supported on Pie and above,
technically. They absolutely do work for Q+, but I cannot get the native shadow
colors to work _at all_ on Pie itself, with or without this library involved.
All of the relevant methods and attributes were introduced with that version,
and the documentation indicates that they should work like normal, but none of
the emulators I've tested on show anything but black shadows. I can't find
mention of anyone else having the same issue, though, so I'm completely baffled
by this.

The demo app's Intro page has a setup that lets you fiddle with the shadow
color, so that could be used as a quick test, if you're curious. It is set up to
fall back to the new color compat mechanism for API levels <28, but 28 itself
uses the native ambient and spot colors.

### GitHub Issues

[The Issues feature][Issues] for this repository is active. Please report bugs
and any other problems there, for any version of the library.

Download numbers indicate that many projects are still using old versions. If
that's due to unaddressed bugs or other issues in the newer releases, please
let me know about them. I'd really appreciate the opportunity to improve things.


  [SOViewAnswer]: https://stackoverflow.com/a/70076301

  [NewIssue]: https://github.com/zed-alpha/shadow-gadgets/issues/new

  [RecyclerViewRef]: ../blob/main/view/src/main/kotlin/com/zedalpha/shadowgadgets/view/shadow/ShadowSwitch.kt#L124

  [SOComposeAnswer]: https://stackoverflow.com/a/71868521

  [PerformanceOverhead]: https://github.com/zed-alpha/shadow-gadgets/wiki/Color-compat#performance-and-overhead

  [Issues]: https://github.com/zed-alpha/shadow-gadgets/issues