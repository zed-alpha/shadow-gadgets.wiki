**Package:** `com.zedalpha.shadowgadgets.view`

The clip feature's other main limitation comes on Android R and above, when
calculating the clip `Path` for `View`s with irregular shapes; i.e., `View`s
that aren't rectangles, regular round rectangles, or circles. Reflection is
required to get at the `Path` that describes those irregular shapes, and the
increasing restrictions on non-SDK interfaces have finally made that field
inaccessible. For these cases, the library has a `ViewPathProvider` interface
that works very similarly to the framework's `ViewOutlineProvider` class,
allowing the user to set the necessary `Path`.

```kotlin
fun interface ViewPathProvider {
    fun getPath(view: View, path: Path)
}
```

For example, this custom `View` shapes its `Outline` like a puzzle piece based
on its size, and then uses that shape `Path` in the library's interface to set
the input parameter:

```kotlin
@RequiresApi(30)
class PuzzlePieceView constructor(
    context: Context,
    attrs: AttributeSet? = null
) : View(context, attrs) {

    private val viewPath = Path()

    private val paint = Paint(Paint.ANTI_ALIAS_FLAG)

    init {
        outlineProvider = object : ViewOutlineProvider() {
            override fun getOutline(view: View, outline: Outline) {
                val sideLength = minOf(view.width, view.height).toFloat()
                viewPath.setToPuzzlePiece(sideLength)
                outline.setPath(viewPath)
            }
        }
        pathProvider = ViewPathProvider { _, path ->
            path.set(viewPath)
        }
        clipOutlineShadow = true

        paint.color = Color.argb(64, 0, 0, 255)
        outlineAmbientShadowColor = Color.BLUE
        outlineSpotShadowColor = Color.BLUE
        elevation = 15F
    }

    override fun onDraw(canvas: Canvas) {
        canvas.drawPath(viewPath, paint)
    }
}
```

The `setToPuzzlePiece()` function is available in the `demo` module, if a full
working example would be helpful ([link][PuzzlePiece]). Give it a non-zero
width and height, and increase the theme alphas a bit, and it'll produce
something like:

<p align="center">
<img
src="https://github.com/zed-alpha/shadow-gadgets/blob/master/images/view_path_provider.png"
alt="A translucent blue View shaped like a puzzle piece, with a blue clipped shadow."
width="25%" />
</p>

Do note that the `ViewPathProvider` is a fallback, not an override. It will only
be checked if the library is unable to determine the `Path` on its own. If a
non-empty `Path` cannot be resolved – with or without a `ViewPathProvider` –
then a shadow simply won't be drawn.

Also included in the library is the `MaterialComponentsViewPathProvider` object,
a concrete implementation of this interface that will automatically handle
figuring the `Path` on `View`s with a `MaterialShapeDrawable` background, which
is how many modern library components get their overall shape and appearance.

```kotlin
shapedButton.pathProvider = MaterialComponentsViewPathProvider
```

This is a separate object that needs to be set manually so that
`MaterialShapeDrawable` and related classes can be stripped at compile time,
if they're not being used otherwise.

## Examples

The demo app's [Irregular page][IrregularTopic] has a demonstration of its use,
as well as a more straightforward example of using `ViewPathProvider`.


  [PuzzlePiece]:../blob/master/demo/src/main/java/com/zedalpha/shadowgadgets/demo/topic/DrawableTopic.kt#L101

  [IrregularTopic]:../blob/master/demo/src/main/java/com/zedalpha/shadowgadgets/demo/topic/IrregularTopic.kt