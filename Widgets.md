```xml
<de.wackernagel.android.sidekick.widgets.ForegroundRelativeLayout 
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:foreground="?attr/selectableItemBackground"
    android:foregroundGravity="fill">
    ...
</ de.wackernagel.android.sidekick.widgets.ForegroundRelativeLayout>
```

```xml
<de.wackernagel.android.sidekick.widgets.CircularRevealView
    android:id="@+id/circularRevealView"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:color="@android:color/white"/>
```
```java
final CircularRevealView circularRevealView = (CircularRevealView) findViewById( R.id.circularRevealView );
circularRevealView.enterReveal( new int[]{ centerWidth, centerHeight } );
```