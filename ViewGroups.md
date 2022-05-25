# ViewGroups

**Package:** `com.zedalpha.shadowgadgets.viewgroup`

<br />

The interface and XML attributes listed below are common to both categories of `ViewGroup`s, [Regular](./Regular_ViewGroups.md) and [Recycling](./Recycling_ViewGroups.md).

In the interface, the `isUsingShadowsFallback` property indicates whether this `ViewGroup` is using the fallback drawing method, as described in [the ShadowFallbackStrategy section](https://github.com/zed-alpha/shadow-gadgets/blob/master/README.md#shadowfallbackstrategy). If `true`, this could be because the primary drawing method is unavailable, or [the `forceShadowsFallbackMethod` flag](./Clipped_Shadows.md#forceshadowsfallbackmethod) has been set on this `ViewGroup`.

The other three properties are conveniences for setting common values on all children, and are rather self-explanatory. Since they and their corresponding attributes are really only meant to allow setups from layout XML, all three can only be set or modified until the `ViewGroup` is first attached to a `Window`. After that, the corresponding properties should be set on the individual `View`s themselves instead.

An XML attribute of the same name exists for each of those three attributes, as well as one for `forceShadowsFallbackMethod`. For example:

```xml
<com.zedalpha.shadowgadgets.viewgroup.ClippedShadowsRelativeLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    …
    app:clipAllChildShadows="true"
    app:childClippedShadowsPlane="background"
    app:childShadowsFallbackStrategy="changePlane"
    app:forceShadowsFallbackMethod="true">
```

<br />


## Interfaces

### ClippedShadowsViewGroup

The interface that all of the library's custom `ViewGroup`s implement.

```kotlin
sealed interface ClippedShadowsViewGroup
```

**Properties**

#### isUsingShadowsFallback

Indicates whether this `ViewGroup`'s shadow controller is using the fallback drawing method, due to the primary one being unavailable, and/or [the `forceShadowsFallbackMethod` flag](./Clipped_Shadows.md#forceshadowsfallbackmethod) being set on the `ViewGroup`.

```kotlin
val isUsingShadowsFallback: Boolean
```

<br />

#### clipAllChildShadows

If non-null, sets `View.clipOutlineShadow` to the value on each child as it's added to this `ViewGroup`.

```kotlin
var clipAllChildShadows: Boolean?
```

**Default value:** `null`

<br />

#### childClippedShadowsPlane

If non-null, sets `View.clippedShadowPlane` to the value on each child as it's added to this `ViewGroup`.

```kotlin
var childClippedShadowsPlane: ClippedShadowPlane?
```

**Default value:** `null`

<br />

#### childShadowsFallbackStrategy

If non-null, sets `View.shadowFallbackStrategy` to the value on each child as it's added to this `ViewGroup`.

```kotlin
var childShadowsFallbackStrategy: ShadowFallbackStrategy?
```

**Default value:** `null`

<br />


## XML attributes

### Parent attributes

#### `app:clipAllChildShadows`

Sets the value of the `ClippedShadowsViewGroup`'s `clipAllChildShadows` property.

Format: `boolean`

<br />

#### `app:childClippedShadowsPlane`

Sets the value of the `ClippedShadowsViewGroup`'s `childClippedShadowsPlane` property.

Format: `enum`

Values: `foreground`, `background`

<br />

#### `app:childShadowsFallbackStrategy`

Sets the value of the `ClippedShadowsViewGroup`'s `childShadowsFallbackStrategy` property.

Format: `enum`

Values: `none`, `changePlane`, `disableShadow`

<br />

#### `app:forceShadowsFallbackMethod`

Convenience for setting [the `forceShadowsFallbackMethod` flag](./Clipped_Shadows.md#forceshadowsfallbackmethod) on this `ViewGroup`.

Format: `boolean`

<br />