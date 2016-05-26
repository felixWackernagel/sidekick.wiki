## Note
* The MediaUtils create a sub directory inside your external public pictures directory named like your MediaConfig applicationName.
* The image result is copied and stored inside your external public pictures directory
* Each added or removed media uses and notifies the MediaStore ContentProvider
* The default MediaConfig creates JPG images in a quality of 76% from the original ones.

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