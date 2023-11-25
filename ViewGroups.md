**Package:** [`com.zedalpha.shadowgadgets.view.viewgroup`][viewgroup]

There are two general categories of `ViewGroup`s: Recycling and Regular. Their
primary function is to act as helpers that can automatically set shadow
properties on their children from attributes in layout XML. They can also be
created programmatically, but the automatic setting behavior only works during
initialization, as explained below in [Behavior](#behavior).

The Recycling groups also implement special behavior to maintain their
children's shadows across the repeated detach/reattach cycles that happen while
scrolling, preventing the shadows from constantly disposing of themselves only
to be immediately recreated. Additionally, with the introduction of the `Inline`
plane, all of the groups are able to take over their child shadows' draws,
allowing them to be inlined without the clip setting restrictions that exist for
non-library parents.

The current groups all implement the [`ShadowsViewGroup`][ShadowsViewGroup]
interface:

```kotlin
sealed interface ShadowsViewGroup {
    var clipAllChildShadows: Boolean
    var childShadowsPlane: ShadowPlane
    var childOutlineShadowsColorCompat: Int
    var forceChildOutlineShadowsColorCompat: Boolean
    var ignoreInlineChildShadows: Boolean
}
```

Each property has a corresponding XML attribute with the exact same name and
possible values. The first four are conveniences for setting a single value on
all of the group's children. The last one is a flag to disable the group's
takeover of `Inline` shadow draws, as it causes the native child draw routine to
be altered a bit, and is best avoided in certain situations.

`ShadowsViewGroup` is a replacement for the previous
[`ClippedShadowsViewGroup`][ClippedShadowsViewGroup], which is now deprecated.
In order to deprecate all of the old groups without breaking things,
`ShadowsViewGroup` currently extends `ClippedShadowsViewGroup`, and all of the
concrete implementations are likewise arranged; e.g., `ShadowsFrameLayout`
extends `ClippedShadowsFrameLayout`.

The library currently includes the deprecated predecessors for all of Recycling
and Regular groups mentioned in the following sections. They all have the same
names as the newer ones simply prepended with `Clipped`;
e.g., `ClippedShadowsRecyclerView`. They all behave exactly the same as the
previous ones, but the old `Clipped` versions lack the color compat properties,
and they will eventually be removed from the library altogether.

## Behavior

To help prevent confusion about the runtime behavior, all of the group
properties mentioned above are only really applicable during initialization;
e.g., during XML layout inflation, or in code from `onCreate()`. The same is
true for the child XML attributes that Regular groups handle, discussed below.
Children added to a `ShadowsViewGroup` after the group has first attached to a
`Window` will not have any shadow properties set automatically, and the values
of the group's properties can no longer be changed. (This isn't completely
accurate for Recycling groups, since they need to generate and add their
children after they themselves have attached, but I think point is clear.)

## Recycling ViewGroups

By default, the library's shadow objects dispose of themselves whenever the
target `View` is detached from the hierarchy. Since Recycling `ViewGroup`s
continually detach and reattach their children during scroll events, this would
cause some rather inefficient handling with the default behavior. To that end,
the library offers these customized Recycling `ViewGroup` subclasses that are
optimized for shadows on all of their children:

+ `ShadowsRecyclerView`
+ `ShadowsListView`
+ `ShadowsExpandableListView`
+ `ShadowsGridView`
+ `ShadowsStackView`

Each implements the `ShadowsViewGroup` interface but otherwise behaves exactly
like its base `ViewGroup`, and is a drop-in replacement in both code and XML.
For example:

```xml
<com.zedalpha.shadowgadgets.view.viewgroup.ShadowsRecyclerView
    android:id="@+id/recycler_view"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    … />
```

By default, the Recycling groups all set `clipOutlineShadow = true` on each of
their children, because that was their original and only feature. If a
Recycling group is being used for only the color compat feature, without the
clip, the default behavior should be disabled by setting
`app:clipAllChildShadows="false"` on the group in XML, or with the
corresponding property in code. If the children need library properties set
individually, that can be done in the `Adapter`.

Additionally, Recycling groups do not take over `Inline` shadow draws for
their children by default – i.e., `ignoreInlineChildShadows = true`. A group
taking over draws involves modifying the normal child routine a bit, and we'd
like to avoid that for groups that need to redraw rapidly while scrolling. Their
most common uses usually don't involve setups which would necessitate using that
plane anyway. If a Recycling group does need to handle those `Inline` draws –
e.g., in a `ShadowsStackView` full of overlapping `CardView`s – it can be
enabled by setting `app:ignoreInlineChildShadows="false"` on the group in XML,
or with the corresponding property in code.

## Regular ViewGroups

The Regular groups have all of the same library properties as the Recycling
ones. However, they _do_ take over `Inline` child shadow draws by default –
i.e., `ignoreInlineChildShadows = false` – so that the `clipChildren` and
`clipToOutline` settings discussed on [the `ShadowPlane` page][InlineClips]
are not required. It seems preferable to have everything working out of the box
with this type, since individual shadows going missing unexpectedly can be hard
to diagnose in the editor and during test runs.

The main advantage of the Regular ones, though, is that they can recognize
certain library attributes on their children in XML, so values for those
properties can be set in layout, and they will be automatically applied during
inflation without any extra code needed.

+ `app:shadowPlane`
+ `app:clipOutlineShadow`
+ `app:outlineShadowColorCompat`
+ `app:forceOutlineShadowColorCompat`

The XML values for each correspond to the code values just as one would expect.
For example:

```xml
<com.zedalpha.shadowgadgets.view.viewgroup.ShadowsFrameLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    …
    app:ignoreInlineChildShadows="true">

    <Button
        android:id="@+id/translucent_button"
        …
        app:shadowPlane="inline"
        app:clipOutlineShadow="true"
        app:outlineShadowColorCompat="#FF0000"
        app:forceOutlineShadowColorCompat="true" />

</com.zedalpha.shadowgadgets.view.viewgroup.ShadowsFrameLayout>
```

For the purposes of consistent behavior across all of the different `ViewGroup`
types, these attributes will work properly only on `View`s with IDs that are
unique within the `ViewGroup`. They are ignored on children that do not have an
`android:id`.

The following comprise the full list of Regular `ShadowsViewGroup`s:

+ `ShadowsChipGroup`
+ `ShadowsConstraintLayout`
+ `ShadowsCoordinatorLayout`
+ `ShadowsFrameLayout`
+ `ShadowsLinearLayout`
+ `ShadowsMaterialButtonToggleGroup`
+ `ShadowsMotionLayout`
+ `ShadowsRadioGroup`
+ `ShadowsRelativeLayout`

As with the Recycling groups, they all implement `ShadowsViewGroup`, and each is
a drop-in replacement for its base `ViewGroup` in both code and XML.

## Examples

The demo app's [Apply page][ApplyTopic] has an example of both Recycling and
Regular groups.


  [viewgroup]:https://zed-alpha.github.io/shadow-gadgets/view/com.zedalpha.shadowgadgets.view.viewgroup/index.html

  [ShadowsViewGroup]:https://zed-alpha.github.io/shadow-gadgets/view/com.zedalpha.shadowgadgets.view.viewgroup/-shadows-view-group/index.html

  [ClippedShadowsViewGroup]:https://zed-alpha.github.io/shadow-gadgets/view/com.zedalpha.shadowgadgets.view.viewgroup/-clipped-shadows-view-group/index.html

  [InlineClips]:ShadowPlane#non-library-parents

  [ApplyTopic]:../blob/master/demo/src/main/java/com/zedalpha/shadowgadgets/demo/topic/ApplyTopic.kt