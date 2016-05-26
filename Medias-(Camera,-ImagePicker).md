## Camera

### 1. Create a constant media config
```java
private static MediaConfig config = new MediaConfig( "MyApp" );
```
### 2. Trigger the camera
```java
button.setOnClickListener(new View.OnClickListener() {
    @Override
    public void onClick(View v) {
        MediaUtils.startCameraForResult( v.getContext(), config );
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
            // internal occurred an error
            ...
        } else {
            String filePath = result.getMediaPath();
        }
    }
}
```