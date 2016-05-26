## Camera

``java
private static MediaConfig config = new MediaConfig( "MyApp" );
...
button.setOnClickListener(new View.OnClickListener() {
    @Override
    public void onClick(View v) {
        MediaUtils.startCameraForResult( v.getContext(), config );
    }
});
...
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
``