**Package:** `com.zedalpha.shadowgadgets.view.inflation`

[The latest published release][release] of the library still uses the old
version of `inflation` that started out with a single purpose, but ended up with
several additions that were poorly planned and sometimes redundant. [The
previous revision of this page][revision] is more appropriate to that version,
but I can't guarantee that it's 100% accurate. (NB: The links in the custom
sidebar break when viewing old revisions.)

The new version of `inflation` has changed pretty drastically, as the library
has evolved quite a bit, and there is significant breakage without any
deprecation stage. My apologies, if that's an inconvenience for anyone.

- The `TagMatcher`s have been removed completely, since they became rather
  pointless and confused the semantics.
- The helpers now apply library attributes only and exactly as they're found on
  the layout tags in the XML.
- Everything is off by default.

This wiki page is current to the code but is linked only from the Home page for
now. A page has also been (re)added to the `demo` app, but [its entry in
`MainActivity`][topic] has been commented out, so it's disabled by default.

<br />

## Description

These helpers plug into the inflation pipeline in order to look for and process
library attributes in layout XML without having to use any of the specialized
`ShadowsViewGroup`s as parents. To illustrate, in the following snippet, the
`Button`'s `app:clipOutlineShadow` attribute works because its parent is a
`ShadowsFrameLayout`.

```xml
<com.zedalpha.shadowgadgets.view.viewgroup.ShadowsFrameLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    …>

    <Button
        android:id="@+id/translucent_button"
        …
        app:clipOutlineShadow="true" />  <!-- Handled by its parent. -->

</com.zedalpha.shadowgadgets.view.viewgroup.ShadowsFrameLayout>
```

If you're unable to use a `ShadowsViewGroup` parent, for whatever reason, these
helpers can handle library attributes on any arbitrary `View`, no matter its
setting.

```xml
<FrameLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    …>

    <Button
        android:id="@+id/translucent_button"
        …
        app:clipOutlineShadow="true" />  <!-- Works with inflation helper. -->

</FrameLayout>
```

## Configuration

There are helpers for three different configurations, since they have different
ways to hook into inflation:

- A plain ol' platform `Activity` with a system `Theme`.
- An `AppCompatActivity` with a `Theme.AppCompat`.
- An `AppCompatActivity` with a `Theme.MaterialComponents`.

If you're using either of the AppCompat or the MaterialComponents helpers,
you'll need to manually add the appropriate rule below to your
`proguard-rules.pro` file.

```
-keep class com.zedalpha.shadowgadgets.view.inflation.AppCompatShadowHelper
-keep class com.zedalpha.shadowgadgets.view.inflation.MaterialComponentsShadowHelper
```

## Application

Since a MaterialComponents setup is the most common these days, we'll go over
the helpers from newest to oldest.

### MaterialComponents Helper

The helper class for this version is `MaterialComponentsShadowHelper`, and it
can be attached either through resources, or programmatically in the `Activity`
itself.

- #### Through resources

  In the relevant theme, this helper class is set as the `viewInflaterClass`.

  ```xml
  <style name="Theme.YourApp" parent="Theme.MaterialComponents…">
      …
      <!-- You can use either the fully qualified class name… -->
      <item name="viewInflaterClass">com.zedalpha.shadowgadgets.view.inflation.MaterialComponentsShadowHelper</item>

      <!-- Or, a string resource of that name is also provided, as a convenience. -->
      <item name="viewInflaterClass">@string/material_components_shadow_helper</item>
  </style>
  ```

- #### Programmatically

  In code, the `attachMaterialComponentsShadowHelper()` extension function on
  `AppCompatActivity` simply sets that `viewInflaterClass` value dynamically,
  for the current `Activity` instance only. It must be called _before_ the
  `super.onCreate()` call.

  ```kotlin
  class ComponentsActivity : AppCompatActivity(R.layout.activity_components) {

      override fun onCreate(savedInstanceState: Bundle?) {
          attachMaterialComponentsShadowHelper()
          super.onCreate(savedInstanceState)
          …
      }
  }
  ```

<br />

### AppCompat Helper

The only differences between this version and the Material Components one above
are the names of the helper class and attach function. They are kept wholly
separate mainly to allow those not using Material Components to have the
pertinent components stripped at build time.

- #### Through resources

  ```xml
  <style name="Theme.YourApp" parent="Theme.AppCompat…">
      …
      <!-- Either -->
      <item name="viewInflaterClass">com.zedalpha.shadowgadgets.view.inflation.AppCompatShadowHelper</item>

      <!-- Or -->
      <item name="viewInflaterClass">@string/appcompat_shadow_helper</item>
  </style>
  ```

- #### Programmatically

  In code, the relevant function is named `attachAppCompatShadowHelper()`
  instead.

  ```kotlin
  class CompatActivity : AppCompatActivity(R.layout.activity_compat) {

      override fun onCreate(savedInstanceState: Bundle?) {
          attachAppCompatShadowHelper()
          super.onCreate(savedInstanceState)
          …
      }
  }
  ```

  It also must be called before the `super.onCreate()` call, and has available
  the same overloads as `attachMaterialComponentsShadowHelper()`.

<br />

### Platform Helper

In code, using this with a platform `Activity` class is quite similar to the
library setups, the analogous function named simply `attachShadowHelper()` in
this case.

- #### Programmatically

  ```kotlin
  class PlatformActivity : Activity() {

      override fun onCreate(savedInstanceState: Bundle?) {
          super.onCreate(savedInstanceState)
          attachShadowHelper()
          setContentView(R.layout.activity_platform)
          …
      }
  }
  ```

  Note, however, that the attach function is called immediately _after_ the
  `super.onCreate()` call this time, though still before the first call to
  `setContentView()`.

- #### Through resources

  Unfortunately, there is no `viewInflaterClass` attribute in the platform; that
  is a feature of AppCompat (and therefore Material Components, as well). In
  order to be able to apply this externally, without needing to modify the
  `Activity` classes, the attach function can be called on the `Activity`
  instances as they're passed to an `ActivityLifecycleCallbacks` object
  registered in a custom `Application` class. For example:

  ```kotlin
  class ShadowHelperApplication : Application() {

      override fun onCreate() {
          super.onCreate()

          registerActivityLifecycleCallbacks(
              ActivityCreatedCallback { activity, _ ->
                  activity.attachShadowHelper()
              }
          )
      }
  }
  ```

  where `ActivityCreatedCallback` is a functional `interface` extending
  `ActivityLifecycleCallbacks` with empty defaults for the unused functions.
  This class unconditionally attaches the platform helper to every `Activity`.
  If that happens to be sufficient for your setup, `ShadowHelperApplication` is
  actually included in the library, and can be applied like any other custom
  `Application`.

  ```xml
  <application
      android:name="com.zedalpha.shadowgadgets.inflation.ShadowHelperApplication"
      … />
  ```

  If you need to alter that behavior, or to integrate this with an existing
  `Application` subclass, you can use `ShadowHelperApplication` as just an
  example.


  [release]: ../releases/tag/2.2.1

  [revision]: https://github.com/zed-alpha/shadow-gadgets/wiki/Layout-Inflation-Helpers/807a091f689bf839cfe1c1a96a32012458af9c8c

  [topic]: ../blob/main/demo/src/main/kotlin/com/zedalpha/shadowgadgets/demo/MainActivity.kt#L88

  [docs]: https://zed-alpha.github.io/shadow-gadgets/view/com.zedalpha.shadowgadgets.view.inflation/index.html