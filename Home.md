# Shadow Gadgets

A utility library for Android with various tools to help fix the elevation shadow artifacts visible on `View`s with transparent or translucent backgrounds.

<br />


## General

+ ### [Jetpack Compose](https://gist.github.com/zed-alpha/3dc931720292c1f3ff31fa6a130f52cd)

    The modern UI toolkit makes accomplishing the core fix relatively simple, and is so new that it's arguably of little benefit to attempt to devise a one-size-fits-all, externally-applicable solution in it to add to the library. For now, the linked gist has several examples that are pretty much usable as-is.

+ ### [Layout Inflation Helpers](./Inflation_Helpers.md)

    These serve as another means to apply the shadow properties through layout XML and inflation, but they are mainly geared toward doing so in existing setups with minimal changes.

<br />

## API Reference

+ ### [Clipped Shadows](./Clipped_Shadows.md)

    The three core library properties, related enum classes, etc.

+ ### [ViewGroups](./ViewGroups.md)

    The `ClippedShadowsViewGroup` interface, and common XML attributes.

+ ### [Recycling ViewGroups](./Recycling_ViewGroups.md)

    The custom implementations of `RecyclerView` and platform `AdapterView` subclasses.

+ ### [Regular ViewGroups](./Regular_ViewGroups.md)

    The various non-recycling ones, including customizations of both platform and Jetpack classes.

+ ### [ShadowDrawable](./ShadowDrawable.md)

    The `ShadowDrawable` class.

+ ### [Layout Inflation](./Inflation_Reference.md)

    The three inflation helpers for the various configurations, the `TagMatcher` interface and related functions, etc.