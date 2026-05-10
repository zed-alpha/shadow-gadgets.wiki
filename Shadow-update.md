**Package:** [`com.zedalpha.shadowgadgets.view`][package]

<br />

Helper functions for modifying multiple library shadow properties
simultaneously.

<br />

## `View.updateShadow`

<sup>([docs][View.updateShadow])</sup>

```kotlin
public fun View.updateShadow(block: View.() -> Unit)
```

An update function that takes a lambda in which multiple shadow properties can
be modified while minimizing the internal operations that the library must
perform. This is especially useful in recycling `Adapter`s that modify multiple
shadow properties.

## `View.resetShadow`

<sup>([docs][View.resetShadow])</sup>

```kotlin
public fun View.resetShadow()
```

A convenience that resets all of the properties of a target's library shadow,
effectively disabling it and restoring the native, presumably broken one. Mainly
meant for testing and debugging.

<br />

## Examples

The demo app uses `updateShadow()` [in the `ViewRootTopic` class][ViewRootTopicUpdate].


[package]: https://zed-alpha.github.io/shadow-gadgets/view/com.zedalpha.shadowgadgets.view/index.html

[View.updateShadow]: https://zed-alpha.github.io/shadow-gadgets/view/com.zedalpha.shadowgadgets.view/update-shadow.html

[View.resetShadow]: https://zed-alpha.github.io/shadow-gadgets/view/com.zedalpha.shadowgadgets.view/reset-shadow.html

[ViewRootTopicUpdate]: ../blob/main/demo/src/main/kotlin/com/zedalpha/shadowgadgets/demo/topic/ViewRootTopic.kt#L81