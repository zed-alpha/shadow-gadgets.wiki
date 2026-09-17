**Package:** [`com.zedalpha.shadowgadgets.compose`][package]

<br />

As far as desired functionality, these should behave exactly like the originals,
just with the content area clipped out.

The only functional differences would be bug fixes; e.g., at the time of writing
this, both original `dropShadow()` functions fail to update if you change the
`shape`. I mean circle to rectangle, say, not size changes. The library
functions, conversely, handle the `shape` correctly.

<br />

## Modifier.clippedDropShadow

The simple version takes a `Shadow` object, and will recompose with every
change.

```kotlin
fun Modifier.clippedDropShadow(
    shape: Shape,
    shadow: Shadow
): Modifier
```

It is a drop-in replacement for [`Modifier.dropShadow`][dropShadowSimple].

<br />

## Lambda

The lambda version allows for updating shadow properties without recomposition.

```kotlin
fun Modifier.clippedDropShadow(
    shape: Shape,
    block: DropShadowScope.() -> Unit
): Modifier
```

It is a drop-in replacement for the [`Modifier.dropShadow`][dropShadowLambda].

<br />

## Demo links

An example of the lambda version can be found [in
`ComposeDropTopic.kt`][ComposeDropTopic].

[package]:
  https://zed-alpha.github.io/shadow-gadgets/compose/com.zedalpha.shadowgadgets.compose/index.html
[dropShadowSimple]:
  https://developer.android.com/reference/kotlin/androidx/compose/ui/Modifier#(androidx.compose.ui.Modifier).dropShadow(androidx.compose.ui.graphics.Shape,androidx.compose.ui.graphics.shadow.Shadow)
[dropShadowLambda]:
  https://developer.android.com/reference/kotlin/androidx/compose/ui/Modifier#(androidx.compose.ui.Modifier).dropShadow(androidx.compose.ui.graphics.Shape,kotlin.Function1)
[ComposeDropTopic]:
  ../blob/main/demo/src/main/kotlin/com/zedalpha/shadowgadgets/demo/topic/ComposeDropTopic.kt#L199
