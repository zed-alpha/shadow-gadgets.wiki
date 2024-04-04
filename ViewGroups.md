**Package:** `com.zedalpha.shadowgadgets.view.viewgroup`

There are two general categories of `ViewGroup`s: Recycling and Regular. Their
primary function is to act as helpers that can automatically set shadow
properties on their children from attributes in layout XML. They can also be
created programmatically, but the automatic setting behavior only works during
initialization, as explained below in [Behavior](#behavior).

These groups also have a special behavior with shadows in the
[`Inline`][Inline] plane, to handle those rare cases where a library shadow
must be interleaved between the target's siblings, but the required layout
settings cannot be accommodated.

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
be altered a bit, and is best avoided in certain situations. (If you have to
deal with `ignoreInlineChildShadows`, I apologize. Between the counterintuitive
design and "backwards" values, it's extremely confusing. It might be replaced at
some point.)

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
children after they themselves have attached, but I think you get my point.)

## Recycling ViewGroups

There are currently five Recycling groups:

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

Additionally, Recycling groups do _not_ take over `Inline` shadow draws for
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
types, the individual attributes will work properly only on `View`s that have
specified an `android:id`. They are ignored on children without IDs.

The following classes comprise the full list of Regular `ShadowsViewGroup`s:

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

## Lint integration

Many of the built-in lint checks for the base `ViewGroup`s have been adapted to
work for their corresponding library groups; e.g., `MissingConstraints` has been
augmented to work with `ShadowsConstraintLayout`.

In order to replicate their functionalities exactly, the built-in checks are
wrapped in thin implementations that simply look for the relevant library
identifiers instead, and that also set slightly different issue IDs with a
common suffix, in order to avoid interfering with the native registry. The
`lint` block shown below has the complete list of the appended IDs.

I'm fairly certain that I've covered all of the standard checks except for
`RecyclerView`'s `InvalidSetHasFixedSize` check, which is separate from the
built-in ones in the IDE, and is packaged with `RecyclerView` itself. It's
available from [the library's source][RecyclerDetector], and certainly the
easiest solution would be to copy it into the project and alter the few
relevant lines. However, that would require changing my library's license, and
I don't want to do that, for now, anyway. Indeed, all of the copies of the
built-in checks are included here only because I was able to wrap them
programmatically, without having to duplicate any of the source code.

I've not yet tested these against any different major lint versions, but all of
the library's checks are designed to fail silently. If they do somehow cause any
issues of their own, the following is a `lint` block that can be included in
your module's `build.gradle.kts` to disable the whole shebang:

```kotlin
android {
    …
    lint {
        disable += setOf(
            "AdapterViewChildrenSG",                   // ChildCountDetectorSG
            "MissingConstraintsSG",                    // ConstraintLayoutDetectorSG
            "DisableBaselineAlignmentSG",              // InefficientWeightDetectorSG
            "InefficientWeightSG",                     // InefficientWeightDetectorSG
            "NestedWeightsSG",                         // InefficientWeightDetectorSG
            "OrientationSG",                           // InefficientWeightDetectorSG
            "Suspicious0dpSG",                         // InefficientWeightDetectorSG
            "MotionLayoutInvalidSceneFileReferenceSG", // MotionLayoutDetectorSG
            "MotionLayoutMissingIdSG",                 // MotionLayoutIdDetectorSG
            "NestedScrollingSG",                       // NestedScrollingWidgetDetectorSG
            "AnimatorKeepSG",                          // ObjectAnimatorDetectorSG
            "RelativeOverlapSG",                       // RelativeOverlapDetectorSG
            "UseCompoundDrawablesSG",                  // UseCompoundDrawableDetectorSG
            "UselessLeafSG",                           // UselessViewDetectorSG
            "UselessParentSG",                         // UselessViewDetectorSG
            "UnknownIdSG",                             // WrongIdDetectorSG
            "NotSiblingSG",                            // WrongIdDetectorSG
            "InvalidIdSG",                             // WrongIdDetectorSG
            "UnknownIdInLayoutSG",                     // WrongIdDetectorSG
            "MissingIdWithShadowAttributes"            // ShadowAttributesDetector
        )
    }
}
```

The IDs and `Detector` classes that end in `SG` are the adapted built-in checks,
and the common suffix serves to differentiate them from their base issues in the
native registry. (Several `Detector`s handle multiple issues each; the class
repeats are not typos.)

The very last one is a wholly custom check which ensures that children inside
`ShadowsViewGroup`s in layout XML have specified ID attributes, which are
required in order for their shadow attributes to be properly applied by the
parent. Since this check is completely distinct from the built-ins, it doesn't
need the suffixes, which I hope is not terribly confusing.

## Examples

The demo app's [Apply page][ApplyTopic] has an example of both Recycling and
Regular groups.


  [Inline]:https://zed-alpha.github.io/shadow-gadgets/view/com.zedalpha.shadowgadgets.view/-shadow-plane/-inline/index.html

  [ShadowsViewGroup]:https://zed-alpha.github.io/shadow-gadgets/view/com.zedalpha.shadowgadgets.view.viewgroup/-shadows-view-group/index.html

  [ClippedShadowsViewGroup]:https://zed-alpha.github.io/shadow-gadgets/view/com.zedalpha.shadowgadgets.view.viewgroup/-clipped-shadows-view-group/index.html

  [InlineClips]:ShadowPlane#non-library-parents

  [RecyclerDetector]:https://cs.android.com/androidx/platform/frameworks/support/+/androidx-main:recyclerview/recyclerview-lint/src/main/java/androidx/recyclerview/lint/InvalidSetHasFixedSizeDetector.kt

  [AnimatorDetector]:https://cs.android.com/android-studio/platform/tools/base/+/mirror-goog-studio-main:lint/libs/lint-checks/src/main/java/com/android/tools/lint/checks/ObjectAnimatorDetector.kt

  [WrongIdDetector]:https://cs.android.com/android-studio/platform/tools/base/+/mirror-goog-studio-main:lint/libs/lint-checks/src/main/java/com/android/tools/lint/checks/WrongIdDetector.java

  [LintXml]:https://googlesamples.github.io/android-custom-lint-rules/usage/lintxml.md.html

  [ApplyTopic]:../blob/master/demo/src/main/kotlin/com/zedalpha/shadowgadgets/demo/topic/ApplyTopic.kt