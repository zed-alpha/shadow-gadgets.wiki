**Package:** [`com.zedalpha.shadowgadgets.view`][package]

<br />

## `ShadowGadgets`

<sup>([docs][ShadowGadgets])</sup>

```kotlin
public object ShadowGadgets
```

A helper object containing the following properties that affect the library as a
whole.

Properties without default values in their declarations are dependent upon
environmental factors determined at runtime.

<br />

### `isPrimaryDrawMethodAvailable`

<sup>([docs][isPrimaryDrawMethodAvailable])</sup>

```kotlin
public val isPrimaryDrawMethodAvailable: Boolean
```

Indicates whether the library is able to use the primary draw method in the
current environment.

The primary method utilizes `RenderNode`s, which weren't made public in the SDK
until Android Q (API level 29), but have been present and used by the native
framework behind the scenes since Lollipop (21). If the library is unable to
access the necessary classes on Pie (28) and below, it will fall back to drawing
empty `View`s. (Actually, due to the restrictions on non-SDK interfaces that
were introduced with its particular version, Pie always uses the fallback.)

<br />

### `isPrimaryDrawMethodEnabled`

<sup>([docs][isPrimaryDrawMethodEnabled])</sup>

```kotlin
public val isPrimaryDrawMethodEnabled: Boolean
```

Indicates whether the library is using the primary draw method.

Shadows are assigned a method at initialization, so this value does not
necessarily mean that all current shadows are using the same one. If this is
toggled at runtime, the shadows must be as well.

This value _is_ affected by `forceFallbackDrawMethod`; i.e., if that is `true`,
this is `false`, regardless of `isPrimaryDrawMethodAvailable`'s value.

<br />

### `forceFallbackDrawMethod`

<sup>([docs][forceFallbackDrawMethod])</sup>

```kotlin
public var forceFallbackDrawMethod: Boolean = false
```

Forces the library to use the fallback draw method, for easy testing and
debugging.

Normally, the fallback method is used only on API levels 21..28 if the library
is unable to access the (hidden) classes and methods for the primary method in
the current environment.

<br />

### `throwOnUnhandledErrors`

<sup>([docs][throwOnUnhandledErrors])</sup>

```kotlin
public var throwOnUnhandledErrors: Boolean = false
```

The library is now pro-`Exception` in lieu of failing silently, but that's a
hefty change to drop suddenly, so it will sit behind this flag for the time
being. This should be set as early as possible, like in an `Application`
subclass, as is shown in the example linked below.

While this property is `true`, [shadow errors](Shadow-errors) will result in
`ShadowException` _only_ if the target `View` has no
[`doOnShadowModeChange`](ShadowMode#viewdoonshadowmodechange) handler set. If it
does, no `Exception` is thrown, as it's assumed that `ShadowMode.Error`s will be
handled there.

Also while this property is `true`, the
[`View.updateShadow`](Multi–property-update#viewupdateshadow) function should be
used for all multi-property updates, in order to avoid potentially invalid
intermediate states.

<br />

### `suppressLogs`

<sup>([docs][suppressLogs])</sup>

```kotlin
public var suppressLogs: Boolean = false
```

Turns off debug logs for [shadow errors](Shadow-errors). There are no release
logs.

<br />

## Demo links

The demo app's [`DemoApplication`][DemoApplication] has examples of enabling
`throwOnUnhandledErrors` and `forceFallbackDrawMethod`.

[package]:
  https://zed-alpha.github.io/shadow-gadgets/view/com.zedalpha.shadowgadgets.view/index.html
[ShadowGadgets]:
  https://zed-alpha.github.io/shadow-gadgets/view/com.zedalpha.shadowgadgets.view/-shadow-gadgets/index.html
[isPrimaryDrawMethodAvailable]:
  https://zed-alpha.github.io/shadow-gadgets/view/com.zedalpha.shadowgadgets.view/-shadow-gadgets/is-primary-draw-method-available.html
[isPrimaryDrawMethodEnabled]:
  https://zed-alpha.github.io/shadow-gadgets/view/com.zedalpha.shadowgadgets.view/-shadow-gadgets/is-primary-draw-method-enabled.html
[forceFallbackDrawMethod]:
  https://zed-alpha.github.io/shadow-gadgets/view/com.zedalpha.shadowgadgets.view/-shadow-gadgets/force-fallback-draw-method.html
[suppressLogs]:
  https://zed-alpha.github.io/shadow-gadgets/view/com.zedalpha.shadowgadgets.view/-shadow-gadgets/suppress-logs.html
[throwOnUnhandledErrors]:
  https://zed-alpha.github.io/shadow-gadgets/view/com.zedalpha.shadowgadgets.view/-shadow-gadgets/throw-on-unhandled-errors.html
[DemoApplication]:
  ../blob/main/demo/src/main/kotlin/com/zedalpha/shadowgadgets/demo/DemoApplication.kt
