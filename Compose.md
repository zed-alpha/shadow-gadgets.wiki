**Package:** [`com.zedalpha.shadowgadgets.compose`][package]

<br />

The `compose` package comprises only two `Modifier` functions (and one overload)
to replace the inbuilt [`shadow`][shadow].

<br />

## Modifier.clippedShadow

[`clippedShadow`][clippedShadow] behaves just like `shadow`, and the base
function has the exact same signature:

```kotlin
fun Modifier.clippedShadow(
    elevation: Dp,
    shape: Shape = RectangleShape,
    clip: Boolean = elevation > 0.dp,
    ambientColor: Color = DefaultShadowColor,
    spotColor: Color = DefaultShadowColor
)
```

Please note that the `clip` parameter has nothing to do with the clipped shadow
itself. That parameter means the same thing as it does for `shadow`: "When
active, the content drawing clips to the shape."

If this is being used to replace the shadow on an existing `Composable`, it's
important to ensure that the intrinsic shadow is disabled, if it has one, by
zeroing its elevation. For example:

```kotlin
Card(
    backgroundColor = Color.Transparent,
    elevation = 0.dp,
    shape = RoundedCornerShape(15.dp),
    modifier = Modifier
        .size(100.dp)
        .clippedShadow(
            elevation = 10.dp,
            shape = RoundedCornerShape(15.dp)
        )
) {}
```

Color compat has been added to `clippedShadow` with an overload:

```kotlin
fun Modifier.clippedShadow(
    elevation: Dp,
    shape: Shape = RectangleShape,
    clip: Boolean = elevation > 0.dp,
    ambientColor: Color = DefaultShadowColor,
    spotColor: Color = DefaultShadowColor,
    colorCompat: Color = DefaultShadowColor,
    forceColorCompat: Boolean = false
)
```

`forceColorCompat` acts like the corresponding `View` property to force the
compat mechanism to be used on API levels >= 28, for testing and comparisons and
whatnot.

The `colorCompat` parameter defaults to black, which disables the tinting, as
it's the default shadow color. If `Color.Unspecified` is passed, the actual
value will be figured as described below for `shadowCompat`.

<br />

## Modifier.shadowCompat

The [`shadowCompat`][shadowCompat] modifier is useful when only the color compat
functionality is needed, without the clip, in order to save some overhead:

```kotlin
fun Modifier.shadowCompat(
    elevation: Dp,
    shape: Shape = RectangleShape,
    clip: Boolean = elevation > 0.dp,
    ambientColor: Color = DefaultShadowColor,
    spotColor: Color = DefaultShadowColor,
    colorCompat: Color = Color.Unspecified,
    forceColorCompat: Boolean = false
)
```

It has the same parameter list as the `clippedShadow` overload, but here
`colorCompat`'s default value is `Color.Unspecified`, which causes it to be
automatically calculated as a blend of the supplied `ambientColor` and
`spotColor`, in the same manner as described for `ShadowColorsBlender` on the
[Color compat wiki page][ShadowColorsBlenderWiki]. This behavior can be disabled
by passing any other value for `colorCompat`.

<br />

## ShadowLayerPool

The `compose` package's counterpart to `view`'s shared layers mechanism for
reducing overhead is [`ShadowLayerPool`][ShadowLayerPool], which is just a
`CompositionLocalProvider` that supplies a pool for (graphical) compositing
layers to child Composables. It's meant for use with containers that create and
destroy children frequently or rapidly, like `LazyColumn`, but it works like a
regular Provider, and has no restrictions or requirements for descendants.

```kotlin
ShadowLayerPool(size = 20) {
    LazyColumn(…) {
        …
    }
}
```

Note that `size` is the size of the pool, its maximum count, not necessarily the
number of layers it holds at any given time. I don't really have any guidelines
for determining its value, but rapid scrolling seems to pool up to around twice
as many layers as items that are visible at a time, at least.

The library's layers were originally added in order to effect color compat, but
it turns out that they're also useful for avoiding a certain draw defect on API
levels 24..28. The Compose version turns on these layers automatically in those
cases, so this feature might be useful also for plain black clipped shadows on
those levels.

Rather than mess with another annotation, `ShadowLayerPool` is marked
`@ExperimentalColorCompat`, but it's kinda double secret experimental at the
moment, and may be revamped or removed at some point.

<br />

## Examples

The Compose page of the demo app has examples of `clippedShadow`'s basic usage,
as well as demonstrations of how to replace the shadows on existing `material`
Composables with animated elevations – e.g., `FloatingActionButton` – without
having to rewrite them or fiddle with their internals.

- [`ComposeTopic.kt`][ComposeTopic] , [`compose_view.xml`][compose_view]

The first color compat page is set up to demonstrate `shadowCompat`, with
automatic color blending too, alongside the analogous View version.

- [`ComposeIntroPanel.kt`][ComposeIntroPanel] ,
  [`compose_view.xml`][compose_view]

The third color compat page has a stress test setup for Compose right next to
one for Views that is identical, apart from some minor irrelevant color
variations, so they can be compared side by side.

- [`CompatStressTestTopic.kt`][CompatStressTestTopic] ,
  [`fragment_compat_stress_test.xml`][fragment_compat_stress_test]

The last page for color compat demonstrates the Compose `ShadowLayerPool` with a
couple of setups like the one in the stress test.

- [`CompatComposeTopic.kt`][CompatComposeTopic] ,
  [`compose_view.xml`][compose_view]

Those last two pages are performance-oriented, so you might want to utilize some
of the pertinent developer tools when running them; e.g., the [Profile GPU/HWUI
rendering][Profile] tool on the device.


  [package]: https://zed-alpha.github.io/shadow-gadgets/compose/com.zedalpha.shadowgadgets.compose/index.html
  
  [shadow]: https://developer.android.com/reference/kotlin/androidx/compose/ui/Modifier#(androidx.compose.ui.Modifier).shadow(androidx.compose.ui.unit.Dp,androidx.compose.ui.graphics.Shape,kotlin.Boolean,androidx.compose.ui.graphics.Color,androidx.compose.ui.graphics.Color)

  [clippedShadow]: https://zed-alpha.github.io/shadow-gadgets/compose/com.zedalpha.shadowgadgets.compose/clipped-shadow.html

  [shadowCompat]: https://zed-alpha.github.io/shadow-gadgets/compose/com.zedalpha.shadowgadgets.compose/shadow-compat.html

  [ShadowColorsBlenderWiki]: Color-compat#blending-colors

  [ShadowLayerPool]: TODO

  [ComposeTopic]: ../blob/main/demo/src/main/kotlin/com/zedalpha/shadowgadgets/demo/topic/ComposeTopic.kt

  [compose_view]: ../blob/main/demo/src/main/res/layout/compose_view.xml

  [ComposeIntroPanel]: ../blob/main/demo/src/main/kotlin/com/zedalpha/shadowgadgets/demo/topic/compat/ComposeIntroPanel.kt

  [CompatStressTestTopic]: ../blob/main/demo/src/main/kotlin/com/zedalpha/shadowgadgets/demo/topic/compat/CompatStressTestTopic.kt

  [fragment_compat_stress_test]: ../blob/main/demo/src/main/res/layout/fragment_compat_stress_test.xml

  [CompatComposeTopic]: ../blob/main/demo/src/main/kotlin/com/zedalpha/shadowgadgets/demo/topic/compat/CompatComposeTopic.kt

  [Profile]: https://developer.android.com/topic/performance/rendering/inspect-gpu-rendering#enable_rendering_profiler