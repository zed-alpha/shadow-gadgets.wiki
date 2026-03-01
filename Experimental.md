**Package:** [`com.zedalpha.shadowgadgets.view`][package]

<br />

These features are interwoven rather tightly into the core functionalities, so
they're considered experimental for now, until we can be relatively certain that
they won't blow up everyone's projects.

<br />

## `ExperimentalShadowGadgets`

<sup>([docs][ExperimentalShadowGadgets])</sup>

```kotlin
@RequiresOptIn("Nonfinal API. May be altered, moved or removed without notice.")
public annotation class ExperimentalShadowGadgets
```

A new annotation for the following and future features.

<br />

## `ShadowGadgets`

<sup>([docs][ShadowGadgets])</sup>

```kotlin
@ExperimentalShadowGadgets
public object ShadowGadgets
```

A convenience object to hold one-off properties and such. It currently has just
the two flags:

### `suppressLogs`

<sup>([docs][suppressLogs])</sup>

```kotlin
@ExperimentalShadowGadgets
public var suppressLogs: Boolean = false
```

This turns off debug logs for known error states. There are no release logs.

### `throwOnUnhandledErrors`

<sup>([docs][throwOnUnhandledErrors])</sup>

```kotlin
@ExperimentalShadowGadgets
public var throwOnUnhandledErrors: Boolean = false
```

The library is now pro-`Exception` in lieu of failing silently, but that's a
hefty change to drop suddenly, so it will sit behind this flag for the time
being. This should be set as early as possible, like in an `Application`
subclass, as is shown in the demo app's [`DemoApplication`][DemoApplication].

When this is `true`, known error states will throw
[`ShadowException`](#shadowexception)s if the target `View` has no
[`doOnShadowModeChange`](#viewdoonshadowmodechange) handler set. If it does,
it's assumed that `ShadowMode.Error`s will be handled there.

<br />

## `ShadowException`

<sup>([docs][ShadowException])</sup>

```kotlin
@ExperimentalShadowGadgets
public class ShadowException(message: String) : RuntimeException(message)
```

A general `Exception` class for known error states.

<br />

## `ShadowMode`

<sup>([docs][ShadowMode])</sup>

```kotlin
@ExperimentalShadowGadgets
public enum class ShadowMode { Native, Library, Error }
```

An enum describing the possible shadow modes.

- `Native`: The native, broken shadow is still in place.
- `Library`: A library shadow is attached and working normally.
- `Error`: The library encountered an issue and has disabled the shadow.

### `View.shadowMode`

<sup>([docs][View.shadowMode])</sup>

```kotlin
@ExperimentalShadowGadgets
public val View.shadowMode: ShadowMode
```

An extension that returns the receiver's current `ShadowMode`.

### `View.doOnShadowModeChange`

<sup>([docs][View.doOnShadowModeChange])</sup>

```kotlin
@ExperimentalShadowGadgets
public fun View.doOnShadowModeChange(action: (View.(mode: ShadowMode) -> Unit)?)
```

A callback that's meant mainly for error handling.

All known error states are generally fixable with simple design-time property
adjustments except for one: potential failures on non-`ViewGroup` roots, e.g.,
`ImageView`s added directly to `WindowManager`. There's no way to know all the
specific environments in which they may fail, so this runtime callback is
offered as an opportunity for the user to apply their own fallback.

It is recommended to handle this in the same manner as `View` updates in
recycling `Adapter`s: always account for all possible states, since
multi-property updates could potentially involve invalid intermediate states.
For example, _don't_ do this:

```kotlin
target.doOnShadowModeChange { mode ->
    if (mode == ShadowMode.Disabled) {
        foreground = FallbackShadowDrawable()
    }
}
```

Instead, do this:

```kotlin
target.doOnShadowModeChange { mode ->
    foreground =
        if (mode == ShadowMode.Disabled) {
            FallbackShadowDrawable()
        } else {
            null
        }
}
```

…which is precisely how the demo app handles this [in its
`RootTopic` class][RootTopicMode].

<br />

## Shadow update

These functions efficiently update multiple shadow properties at once, deferring
potentially redundant internal operations until they complete.

### `View.updateShadow`

<sup>([docs][View.updateShadow])</sup>

```kotlin
@ExperimentalShadowGadgets
public fun View.updateShadow(block: View.() -> Unit)
```

This is the base function which takes a `block` in which to modify library
shadow properties. Certain internal library mechanisms are suspended until
`block` completes in order to avoid useless or repetitive work.

A good example of usage can be found [in that same `RootTopic`
class][RootTopicUpdate].

### `View.resetShadow`

<sup>([docs][View.resetShadow])</sup>

```kotlin
@ExperimentalShadowGadgets
public fun View.resetShadow()
```

A convenience that resets all of the properties of a target's library shadow,
effectively disabling it and restoring the native (broken) one. Mainly meant for
testing and debugging.


[package]: https://zed-alpha.github.io/shadow-gadgets/view/com.zedalpha.shadowgadgets.view/index.html

[ExperimentalShadowGadgets]: https://zed-alpha.github.io/shadow-gadgets/view/com.zedalpha.shadowgadgets.view/-experimental-shadow-gadgets/index.html

[ShadowGadgets]: https://zed-alpha.github.io/shadow-gadgets/view/com.zedalpha.shadowgadgets.view/-shadow-gadgets/index.html

[suppressLogs]: https://zed-alpha.github.io/shadow-gadgets/view/com.zedalpha.shadowgadgets.view/-shadow-gadgets/suppress-logs.html

[throwOnUnhandledErrors]: https://zed-alpha.github.io/shadow-gadgets/view/com.zedalpha.shadowgadgets.view/-shadow-gadgets/throw-on-unhandled-errors.html

[ShadowException]: https://zed-alpha.github.io/shadow-gadgets/view/com.zedalpha.shadowgadgets.view/-shadow-exception/index.html

[ShadowMode]: https://zed-alpha.github.io/shadow-gadgets/view/com.zedalpha.shadowgadgets.view/-shadow-mode/index.html

[View.shadowMode]: https://zed-alpha.github.io/shadow-gadgets/view/com.zedalpha.shadowgadgets.view/shadow-mode.html

[View.doOnShadowModeChange]: https://zed-alpha.github.io/shadow-gadgets/view/com.zedalpha.shadowgadgets.view/do-on-shadow-mode-change.html

[View.updateShadow]: https://zed-alpha.github.io/shadow-gadgets/view/com.zedalpha.shadowgadgets.view/update-shadow.html

[View.resetShadow]: https://zed-alpha.github.io/shadow-gadgets/view/com.zedalpha.shadowgadgets.view/reset-shadow.html

[DemoApplication]: ../blob/main/demo/src/main/kotlin/com/zedalpha/shadowgadgets/demo/DemoApplication.kt

[RootTopicMode]: ../blob/main/demo/src/main/kotlin/com/zedalpha/shadowgadgets/demo/topic/RootTopic.kt#L92

[RootTopicUpdate]: ../blob/main/demo/src/main/kotlin/com/zedalpha/shadowgadgets/demo/topic/RootTopic.kt#L84