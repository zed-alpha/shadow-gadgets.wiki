# Clipped Shadows

**Package:** `com.zedalpha.shadowgadgets`

The library's main functionality is exposed through a handful of `View` extension properties, and a couple of corresponding enum classes. An additional extension on `ViewGroup` is also offered to aid with developer testing, and a helper object property indicates if the primary drawing method is currently available to the shadow controllers.

<br />

## Extension properties on `View`

### clipOutlineShadow

Sets or gets the status of the clipped shadow fix on the receiver `View`.

```kotlin
var View.clipOutlineShadow: Boolean
```

**Default value:** `false`

<br />

### clippedShadowPlane

Sets or gets the plane that the receiver `View`'s clipped shadow is drawn into.

```kotlin
var View.clippedShadowPlane: ClippedShadowPlane
```

**Default value:** `Foreground`

<br />

### shadowFallbackStrategy

Sets or gets the behavior of the receiver `View`'s clipped shadow when the primary drawing method is unavailable.

```kotlin
var View.shadowFallbackStrategy: ShadowFallbackStrategy
```

**Default value:** `None`

<br />

## Extension properties on `ViewGroup`

### forceShadowsFallbackMethod

Developer tool. Sets or gets the flag on this parent to force its controller to use the fallback drawing method. This is merely a passive flag, and is read by the controller only at its creation on demand. Setting it will _not_ trigger a refresh if a controller and child shadows currently exist.

```kotlin
var ViewGroup.forceShadowsFallbackMethod: Boolean
```

**Default value:** `false`

<br />

## Enum classes

### ClippedShadowPlane

The two planes that clipped shadows can be drawn into.

```kotlin
enum class ClippedShadowPlane
```

**Values**

+ `Foreground`

    The default value performs the shadow draw over the parent's content, during its `ViewOverlay` draw.    

+ `Background`

    This value directs the shadows to be drawn directly after the parent's background, if any.

<br />

### ShadowFallbackStrategy

Optional property adjustments to employ if the fallback drawing method is being used.

```kotlin
enum class ShadowFallbackStrategy
```

**Values**

+ `None`

    The default value does nothing.

+ `ChangePlane`

    This value will cause the fallback shadow to be drawn to the opposite plane.

+ `DisableShadow`

    This value will disable the target's shadow and omit the fallback fix altogether.

<br />

## Objects

### ShadowGadgets

Helper object that currently only provides a property to indicate whether the primary drawing method is available.

```kotlin
object ShadowGadgets
```

**Properties**

+ #### isPrimaryMethodAvailable

    Indicates whether the primary drawing method is available in the current environment.

    ```kotlin
    val isPrimaryMethodAvailable: Boolean
    ```