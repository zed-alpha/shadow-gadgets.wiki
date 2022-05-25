# ShadowDrawable

**Package:** `com.zedalpha.shadowgadgets.viewgroup`

<br />

## Class

```kotlin
class ShadowDrawable : android.graphics.drawable.Drawable
```

<br />


## Companion object properties

### isAvailable

Indicates whether `ShadowDrawable` can be used in the current environment. Must be checked before creating any instances.

```kotlin
val isAvailable: Boolean
```

<br />


## Companion object functions

### fromView

Creates a drawable from the `View`'s current outline and state. Throws an `IllegalStateException` if `isAvailable` returns `false`.

```kotlin
fun fromView(view: View): ShadowDrawable
```

<br />

### fromPath

Creates a drawable with the bounds described by `path`. Only convex `Path`s are supported before API level 29 (Q), per platform restrictions. Throws an `IllegalStateException` if `isAvailable` returns `false`.

```kotlin
fun fromPath(path: Path): ShadowDrawable
```

<br />


## Functions

### updateFromView

Updates the instance from the `View`'s current outline and state.

```kotlin
fun updateFromView(target: View)
```

<br />

### updateFromPath

Updates the instance with the given `Path`. This will only have affect on the shape and size of the shadow. Other properties are unmodified.

```kotlin
fun updateFromPath(path: Path)
```

<br />


## Properties

### elevation

Sets or gets the base z-offset for this drawable, in pixels.

```kotlin
var elevation: Float
```

<br />

### pivotX

Sets or gets the x-axis pivot point for the drawable.

```kotlin
var pivotX: Float
```

<br />

### pivotY

Sets or gets the y-axis pivot point for the drawable.

```kotlin
var pivotY: Float
```

<br />

### rotationX

Sets or gets the degrees of rotation around the x-axis for the drawable.

```kotlin
var rotationX: Float
```

<br />

### rotationY

Sets or gets the degrees of rotation around the y-axis for the drawable.

```kotlin
var rotationY: Float
```

<br />

### rotationZ

Sets or gets the degrees of rotation around the z-axis for the drawable. This is the one often referred to as just plain "rotation".

```kotlin
var rotationZ: Float
```

<br />

### scaleX

Sets or gets the horizontal scaling factor for the drawable.

```kotlin
var scaleX: Float
```

<br />

### scaleY

Sets or gets the vertical scaling factor for the drawable.

```kotlin
var scaleY: Float
```

<br />

### translationX

Sets or gets the x-axis offset for the drawable.

```kotlin
var translationX: Float
```

<br />

### translationY

Sets or gets the y-axis offset for the drawable.

```kotlin
var translationY: Float
```

<br />

### translationZ

Sets or gets the z-axis offset for the drawable.

```kotlin
var translationZ: Float
```

<br />

### ambientShadowColor

Sets or gets the color for the shadow's ambient light source. Only available on API level 28 and above.

```kotlin
var ambientShadowColor: Int
```

<br />

### spotShadowColor

Sets or gets the color for the shadow's spot light source. Only available on API level 28 and above.

```kotlin
var spotShadowColor: Int
```

<br />

### fillPaint

Sets or gets the (optional) `Paint` object used to fill the drawable's inner area after the shadow draw.

```kotlin
var fillPaint: Paint?
```