## Note
* The MediaUtils create a sub directory inside your external public pictures directory named like your MediaConfig applicationName.
* The image result is copied and stored inside your external public pictures directory
* Each added or removed media uses and notifies the MediaStore ContentProvider
* The default MediaConfig creates JPG images in a quality of 76% from the original ones.
* **Hint: At the moment is all work done on the main thread. Maybe you wrap MediaUtils.onActivityResult() in an AsyncTask.**

### 1. Create a constant media config
```java
private static MediaConfig config = new MediaConfig( "MyApp" );
```
### 2. Trigger the camera
```java
button.setOnClickListener(new View.OnClickListener() {
    @Override
    public void onClick(View v) {
        if( MediaUtils.isExternalStorageAccessible() && MediaUtils.isCameraAvailable( context ) ) {
            MediaUtils.startCameraForResult( activityOrFragment, config );
            // or
            MediaUtils.startImagePickerForResult( activityOrFragment );
        }
    }
});
```
### 3. Handle the result
```java
@Override
protected void onActivityResult(int requestCode, int resultCode, Intent data) {
    super.onActivityResult(requestCode, resultCode, data);
    MediaResult result = MediaUtils.onActivityResult( this, config, requestCode, resultCode, data );
    if( result != null ) {
        // MediaUtils processed the intent
        if( result.isCanceled() ) {
            // user canceled requested operation
            ...
        } else if( result.isFailed() ) {
            // result processing failed
            ...
        } else {
            String filePath = result.getMediaPath();
            // i.e. Glide.with( context ).load( new File( filePath ) ).into( imageView );
        }
    }
}
```

### 4. For your interest
The MediaResult is parcelable to keep your result alive on configuration changes.
```java
private MediaResult lastMediaResult;

@Override
protected void onSaveInstanceState(Bundle outState) {
    super.onSaveInstanceState(outState);
    if( lastMediaResult != null ) {
        outState.putParcelable("mediaResult", lastMediaResult);
    }
}

@Override
protected void onCreate(Bundle savedInstanceState) {
    ...
    if( savedInstanceState != null && savedInstanceState.containsKey("mediaResult") ) {
        lastMediaResult = savedInstanceState.getParcelable( "mediaResult" );
    }
}
```

Use the MediaUtils to delete your medias. This method remove the file from the system and updates the MediaStore ContentProvider.
```java
boolean deleted = MediaUtils.deleteMediaFromPath( context, lastMediaResult.getMediaPath() );
```