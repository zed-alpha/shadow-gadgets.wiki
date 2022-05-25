# Regular ViewGroups

**Package:** `com.zedalpha.shadowgadgets.viewgroup`

<br />

The Regular `ViewGroup`s are meant to be inflation helpers to allow setting the library's custom properties on `View`s in layout XML. To that end, the `child` properties in the `ClippedShadowsViewGroup` interface – `clipAllChildShadows`, `childClippedShadowsPlane`, and `childShadowsFallbackStrategy` – only have effect until the `ViewGroup` is first attached to a `Window`. (Each `ViewGroup` can be instantiated directly in code, as well, but the same restriction applies.) After that, the corresponding properties should be manipulated on the child `View`s individually, if needed.

These `ViewGroup`s also recognize attributes for each shadow property on their XML children; those attributes named appropriately `app:clipOutlineShadow`, `app:clippedShadowPlane`, and `app:shadowFallbackStrategy`. A basic example of their usage can be found in [the Regular ViewGroups section of the README](https://github.com/zed-alpha/shadow-gadgets/blob/master/README.md#regular-viewgroups).

Aside from these supplementary property settings on the children at initialization, each custom `ViewGroup` behaves as its superclass normally would.

<br />


## Classes

### ClippedShadowsFrameLayout

```kotlin
class ClippedShadowsFrameLayout(
    context: Context,
    attrs: AttributeSet? = null
    defStyleAttr: Int = 0
    defStyleRes: Int = 0
) : android.widget.FrameLayout, ClippedShadowsViewGroup
```

<br />

### ClippedShadowsLinearLayout

```kotlin
class ClippedShadowsLinearLayout(
    context: Context,
    attrs: AttributeSet? = null
    defStyleAttr: Int = 0
    defStyleRes: Int = 0
) : android.widget.LinearLayout, ClippedShadowsViewGroup
```

<br />

### ClippedShadowRadioGroup

```kotlin
class ClippedShadowRadioGroup(
    context: Context,
    attrs: AttributeSet? = null
) : android.widget.RadioGroup, ClippedShadowsViewGroup
```

<br />

### ClippedShadowsRelativeLayout

```kotlin
class ClippedShadowsRelativeLayout(
    context: Context,
    attrs: AttributeSet? = null
    defStyleAttr: Int = 0
    defStyleRes: Int = 0
) : android.widget.RelativeLayout, ClippedShadowsViewGroup
```

<br />

### ClippedShadowsChipGroup

```kotlin
class ClippedShadowsChipGroup(
    context: Context,
    attrs: AttributeSet? = null
    defStyleAttr: Int = R.attr.chipGroupStyle
) : com.google.android.material.chip.ChipGroup, ClippedShadowsViewGroup
```

<br />

### ClippedShadowsConstraintLayout

```kotlin
class ClippedShadowsConstraintLayout(
    context: Context,
    attrs: AttributeSet? = null
    defStyleAttr: Int = 0
    defStyleRes: Int = 0
) : androidx.constraintlayout.widget.ConstraintLayout, ClippedShadowsViewGroup
```

<br />

### ClippedShadowsCoordinatorLayout

```kotlin
class ClippedShadowsCoordinatorLayout(
    context: Context,
    attrs: AttributeSet? = null
    defStyleAttr: Int = 0
) : androidx.coordinatorlayout.widget.CoordinatorLayout, ClippedShadowsViewGroup
```

<br />

### ClippedShadowsMaterialButtonToggleGroup

```kotlin
class ClippedShadowsMaterialButtonToggleGroup(
    context: Context,
    attrs: AttributeSet? = null
    defStyleAttr: Int = R.attr.materialButtonToggleGroupStyle
) : com.google.android.material.button.MaterialButtonToggleGroup, ClippedShadowsViewGroup
```

<br />

### ClippedShadowsMotionLayout

```kotlin
class ClippedShadowsMotionLayout(
    context: Context,
    attrs: AttributeSet? = null
    defStyleAttr: Int = 0
) : androidx.constraintlayout.motion.widget.MotionLayout, ClippedShadowsViewGroup
```

<br />


## XML attributes

### Child attributes

#### `app:clipOutlineShadow`

Sets the value of the `clipOutlineShadow` property on the particular child.

Format: `boolean`

<br />

#### `app:clippedShadowPlane`

Sets the value of the `clippedShadowPlane` property on the particular child.

Format: `enum`

Values: `foreground`, `background`

<br />

#### `app:shadowFallbackStrategy`

Sets the value of the `shadowFallbackStrategy` property on the particular child.

Format: `enum`

Values: `none`, `changePlane`, `disableShadow`