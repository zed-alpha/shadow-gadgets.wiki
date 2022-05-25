# Layout Inflation Reference

**Package:** `com.zedalpha.shadowgadgets.inflation`

<br />

## Classes

### ShadowHelperApplication

A simple `Application` subclass that unconditionally sets the platform shadow inflater helper on every `Activity` instance that is created. Included mainly for illustrative purposes.

```kotlin
class ShadowHelperApplication : android.app.Application
```

<br />

## Interfaces

### ActivityCreatedCallback

This is an adapter interface with empty defaults for all of `ActivityLifecycleCallbacks` functions except the one.

```kotlin
interface ActivityCreatedCallback : Application.ActivityLifecycleCallbacks
```

**Functions**

+ #### onActivityCreated

    Called when the Activity calls `super.onCreate()`.

    ```kotlin
    onActivityCreated(
        activity: Activity,
        savedInstanceState: Bundle?
    )
    ```

<br />

### TagMatcher

The interface used in selecting XML tags for which to enable the shadow fix.

```kotlin
interface TagMatcher
```

**Functions**

+ #### matches

    Return `true` to have the inflater helper enable the shadow fix for the given `View`.

    ```kotlin
    matches(
        view: View,
        tagName: String,
        attrs: AttributeSet
    ): Boolean
    ```

<br />


## XML attributes

#### `app:clipOutlineShadow`

Indicates whether to enable the fix for the given `<View>`.

Format: `boolean`

<br />

#### `app:shadowTagMatchers`

Theme attribute. Used to point to an XML resource from which to build tag matchers.

Format: `reference`

<br />

#### `app:matchRule`

Tag matcher attribute. Indicates comparison rule for string matching.

Format: `enum`

Values: `equals`, `contains`, `startsWith`, `endsWith`

<br />


## Enum classes

### MatchRule

The comparison rules used for string values in tag matching.

```kotlin
enum class MatchRule
```

**Values**

+ `Equals`

    Corresponds to `String::equals`.

+ `Contains`

    Corresponds to `String::contains`.

+ `StartsWith`

    Corresponds to `String::startsWith`.

+ `EndsWith`

    Corresponds to `String::endsWith`.

<br />


## Constants

### META_DATA_TAG_MATCHERS

Constant of the `name` for manifest `<meta-data>` elements that point to XML resources for tag matchers.

```kotlin
const val META_DATA_TAG_MATCHERS = "com.zedalpha.shadowgadgets.SHADOW_TAG_MATCHERS"
```

<br />


## Extension functions

### Activity.attachShadowHelper()

Attaches the platform helper, and searches the theme and manifest for the (optional) matchers XML reference. Must be called before `setContentView()`.

```
fun Activity.attachShadowHelper()
```

<br />

### Activity.attachShadowHelper(Int)

Attaches the platform helper with matchers built from the provided XML resource. Must be called before `setContentView()`.

```
fun Activity.attachShadowHelper(@XmlRes xmlResId: Int)
```

<br />

### Activity.attachShadowHelper(List\<TagMatcher\>)

Attaches the platform helper with the given list of matchers. Must be called before `setContentView()`.

```
Activity.attachShadowHelper(matchers: List<TagMatcher>)
```

<br />



### AppCompatActivity.attachAppCompatShadowHelper()

Attaches the helper for AppCompat themes, and searches the theme and manifest for the (optional) matchers XML reference. Must be called before `super.onCreate()`.

```
fun AppCompatActivity.attachAppCompatShadowHelper()
```

<br />

### AppCompatActivity.attachAppCompatShadowHelper(Int)

Attaches the helper for AppCompat themes with matchers built from the provided XML resource. Must be called before `super.onCreate()`.

```
fun AppCompatActivity.attachAppCompatShadowHelper(@XmlRes xmlResId: Int)
```

<br />

### AppCompatActivity.attachAppCompatShadowHelper(List\<TagMatcher\>)

Attaches the helper for AppCompat themes with the given list of matchers. Must be called before `super.onCreate()`.

```
fun AppCompatActivity.attachAppCompatShadowHelper(matchers: List<TagMatcher>)
```

<br />




### AppCompatActivity.attachMaterialComponentsShadowHelper()

Attaches the helper for Material Components themes, and searches the theme and manifest for the (optional) matchers XML reference. Must be called before `super.onCreate()`.

```
fun AppCompatActivity.attachMaterialComponentsShadowHelper()
```

<br />

### AppCompatActivity.attachMaterialComponentsShadowHelper(Int)

Attaches the helper for Material Components themes with matchers built from the provided XML resource. Must be called before `super.onCreate()`.

```
fun AppCompatActivity.attachMaterialComponentsShadowHelper(@XmlRes xmlResId: Int)
```

<br />

### AppCompatActivity.attachMaterialComponentsShadowHelper(List\<TagMatcher\>)

Attaches the helper for Material Components themes with the given list of matchers. Must be called before `super.onCreate()`.

```
fun AppCompatActivity.attachMaterialComponentsShadowHelper(matchers: List<TagMatcher>)
```

<br />


## Functions

### idMatcher

Creates a matcher to match a specific `R.id` exactly, or to match (possibly mutiple) ID names by a given comparison rule.

```kotlin
idMatcher(
    @IdRes matchId: Int = View.NO_ID,
    matchName: String? = null,
    matchRule: MatchRule = MatchRule.Equals
): TagMatcher
```

<br />

### nameMatcher

Creates a matcher to match (possibly mutiple) tag names by a given comparison rule.

```kotlin
nameMatcher(
    matchName: String,
    matchRule: MatchRule = MatchRule.Equals
): TagMatcher
```

<br />

---

The `AppCompatShadowHelper` and `MaterialComponentsShadowHelper` classes are both public in order to be accessible to the AppCompat framework. However, for the time being, they are not documented, intentionally.