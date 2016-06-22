## ForegroundRelativeLayout
Draw a drawable above the layout as foreground.

#### Attributes
* android:foreground
* android:foregroundGravity

#### Usage
```xml
<de.wackernagel.android.sidekick.widgets.ForegroundRelativeLayout 
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:foreground="?attr/selectableItemBackground"
    android:foregroundGravity="fill">
    ...
</de.wackernagel.android.sidekick.widgets.ForegroundRelativeLayout>
```

## CircularRevealView
A custom implementation for a circulare reveal animation on all android versions.

#### Attributes
* app:backgroundColor [color]
* app:state [unrevealed, revealed]

#### Usage
```xml
<de.wackernagel.android.sidekick.widgets.CircularRevealView
    android:id="@+id/circularRevealView"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    app:backgroundColor="@color/red"/
    app:state="unrevealed">
```
```java
final CircularRevealView circularRevealView = (CircularRevealView) findViewById( R.id.circularRevealView );
circularRevealView.enterReveal( new int[]{ centerWidth, centerHeight } );
```

## TypefaceTextView
A backport version of TextView which support the Roboto font.
The default font is roboto regular.

#### Attributes
* app:typeface [roboto_black, roboto_bold, roboto_italic, roboto_light, roboto_medium, roboto_regular, roboto_thin]

#### Usage
```xml
<de.wackernagel.android.sidekick.widgets.TypefaceTextView
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    app:typeface="roboto_black"/>
```

## AspectRatioImageView
Choose one of the material design guideline aspect ratios (16:9, 3:2, 4:3, 1:1, 3:4, 2:3).
If no ratio defined then this view behaves like a normal ImageView.

#### Attributes
* app:ratio
* app:aspect

#### Usage
```xml
<de.wackernagel.android.sidekick.widgets.AspectRatioImageView
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:src="..."
    android:scaleType="centerCrop"
    app:ratio="sixteen_nine"
    app:aspect="width"/>
```
The above example draws the image over the full width and keeps an ratio of 16:9 based on the width of the image.