**Package:** [`com.zedalpha.shadowgadgets.view`][package]

<br />

## `ShadowMode`

<sup>([docs][ShadowMode])</sup>

```kotlin
public enum class ShadowMode { Native, Library, Error }
```

An enum describing the possible shadow modes.

- `Native`: The native shadow is in place.
- `Library`: A library shadow is attached and working normally.
- `Error`: The library encountered an issue and has disabled the shadow.

<br />

## `View.shadowMode`

<sup>([docs][View.shadowMode])</sup>

```kotlin
public val View.shadowMode: ShadowMode
```

An extension that returns the receiver's current `ShadowMode`.

<br />

## `View.doOnShadowModeChange`

<sup>([docs][View.doOnShadowModeChange])</sup>

```kotlin
public fun View.doOnShadowModeChange(action: (View.(mode: ShadowMode) -> Unit)?)
```

A callback that's meant mainly for error handling.

[All shadow errors](ShadowException#shadow-errors) are generally fixable with
simple design-time property adjustments, except for one: potential failures on
non-`ViewGroup` roots, e.g., `ImageView`s added directly to `WindowManager`.
There's no way to know all the specific environments in which they may fail, so
this runtime callback is offered as an opportunity for the developer to apply
their own fallback.

It is recommended to handle this in the same manner as `View` updates in
recycling `Adapter`s – always account for all possible states – since
multi-property updates could potentially involve invalid intermediate states.

For example, _don't_ do this:

```kotlin
target.doOnShadowModeChange { mode ->
    if (mode == ShadowMode.Error) {
        foreground = FallbackShadowDrawable()
    }
}
```

Instead, do this:

```kotlin
target.doOnShadowModeChange { mode ->
    foreground =
        if (mode == ShadowMode.Error) {
            FallbackShadowDrawable()
        } else {
            null
        }
}
```

<br />

## Demo links

The demo app handles `Error` modes exactly as shown above [in its
`ViewRootTopic` class][ViewRootTopicMode].

[package]:
  https://zed-alpha.github.io/shadow-gadgets/view/com.zedalpha.shadowgadgets.view/index.html
[ShadowMode]:
  https://zed-alpha.github.io/shadow-gadgets/view/com.zedalpha.shadowgadgets.view/-shadow-mode/index.html
[View.shadowMode]:
  https://zed-alpha.github.io/shadow-gadgets/view/com.zedalpha.shadowgadgets.view/shadow-mode.html
[View.doOnShadowModeChange]:
  https://zed-alpha.github.io/shadow-gadgets/view/com.zedalpha.shadowgadgets.view/do-on-shadow-mode-change.html
[ViewRootTopicMode]:
  ../blob/main/demo/src/main/kotlin/com/zedalpha/shadowgadgets/demo/topic/ViewRootTopic.kt#L88
