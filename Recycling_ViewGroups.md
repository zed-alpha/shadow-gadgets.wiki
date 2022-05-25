# Recycling ViewGroups

**Package:** `com.zedalpha.shadowgadgets.viewgroup`

<br />

The Recycling `ViewGroup`s provide runtime optimization in that they maintain their children's existing shadows through the attach/detach cycles that happen during scrolling, instead of continually creating and destroying new instances. Aside from the supplementary shadow handling, these all behave as their superclasses normally would.

These `ViewGroup`s assume that all of their children are targets, so the `clipAllChildShadows` property in the `ClippedShadowsViewGroup` interface, and its corresponding attribute in XML, are ignored. The `childClippedShadowsPlane` and `childShadowsFallbackStrategy` properties and attributes are still applicable, but their values can be modified only before the `ViewGroup` is first attached to a `Window`.

<br />

## Classes

### ClippedShadowsRecyclerView

```kotlin
class ClippedShadowsRecyclerView(
    context: Context,
    attrs: AttributeSet? = null
    defStyleAttr: Int = 0
    defStyleRes: Int = 0
) : androidx.recyclerview.widget.RecyclerView, ClippedShadowsViewGroup
```

<br />

### ClippedShadowsExpandableListView

```kotlin
class ClippedShadowsExpandableListView(
    context: Context,
    attrs: AttributeSet? = null
    defStyleAttr: Int = android.R.attr.expandableListViewStyle
    defStyleRes: Int = 0
) : android.widget.ExpandableListView, ClippedShadowsViewGroup
```

<br />

### ClippedShadowsGridView

```kotlin
class ClippedShadowsGridView(
    context: Context,
    attrs: AttributeSet? = null
    defStyleAttr: Int = android.R.attr.gridViewStyle
    defStyleRes: Int = 0
) : android.widget.GridView, ClippedShadowsViewGroup
```

<br />

### ClippedShadowsListView

```kotlin
class ClippedShadowsListView(
    context: Context,
    attrs: AttributeSet? = null
    defStyleAttr: Int = android.R.attr.listViewStyle
    defStyleRes: Int = 0
) : android.widget.ListView, ClippedShadowsViewGroup
```

<br />

### ClippedShadowStackView

```kotlin
class ClippedShadowStackView(
    context: Context,
    attrs: AttributeSet? = null
    defStyleAttr: Int = android.R.attr.stackViewStyle
    defStyleRes: Int = 0
) : android.widget.StackView, ClippedShadowsViewGroup
```