> The ObjectCreator interface is used to convert a Cursor to an Object.

## 1. Example Context
We have a ContentProvider which return categories. A simple category has a _id (long)_ and a _name (String)_ like
**[ 1 | "Food" ]** or **[ 2 | "Books" ]**. So lets create a CategoryModel which implements the ObjectCreator.

## 2. ObjectCreator Model/Pojo
Our CategoryModel holds all values of the category table with matching getters. Additionally it overrides the hashCode() and equals() methods for comparisons. The ObjectCreator interface brings the createFromCursor() method. Inside this method we fetch the table data and return a CategoryModel. Nothing else is required or needed. The incoming Cursor has already the right position. To use this model more like a factory, we add a private constructor with some default values and a public static FACTORY field.

```java
public class CategoryModel implements ObjectCreator<CategoryModel> {
    // Factory instance
    public static final CategoryModel FACTORY = new CategoryModel();

    // Database Fields
    private final long id;
    private final String name;

    // ObjectCreator Factory Constructor
    private CategoryModel() {
        this( 0, "" );
    }

    // Default Object Constructor
    public CategoryModel( final long id, final String name ) {
        this.id = id;
        this.name = name;
    }

    // Factory Method
    @Override
    public CategoryModel createFromCursor(Cursor c) {
        // The order of the values is given by 
        // the cursor projection which is fixed in this example.
        // This improves the performance because no index searching
        // is required.

        final long id = c.getLong( 0 );
        final String name = c.getString( 1 );
        return new CategoryModel( id, name );
    }

    public long getId() { return id; }

    public String getName() { return name; }

    @Override
    public boolean equals(Object obj) {...}

    @Override
    public int hashCode() {...}
}
```

## 3. How to use the ObjectCreator
We use Loaders to fetch all categories asynchronous. If you use already a CursorLoader then simple change this one to SimpleObjectCursorLoader and add the type of your ObjectCursor like CategoryModel. Last but not least add the factory instance as parameter and thats it.

```java
@Override
public Loader<ObjectCursor<CategoryModel>> onCreateLoader( int loaderId, Bundle args ) {
    return new SimpleObjectCursorLoader<CategoryModel> (
        context,
        categoryContentUri,
        CategoryModel.FACTORY,
        projection,
        null,
        null,
        null, 
    );
}

@Override
public void onLoadFinished(Loader<ObjectCursor<CategoryModel>> loader, ObjectCursor<CategoryModel> data) {
    if( data != null ) {
        // get CategoryModel of current Cursor position
        final CategoryModel currentModel = data.getObject();
        // or get a List of all CategoryModel's
        final ArrayList<CategoryModel> allList = data.getObjectList();
        // or alternative the memory efficient SparseArray
        final SparseArrayCompat<CategoryModel> allSparseArray = data.getObjects();
    }
}
```

If you already has a Cursor and want this as an object list then use again the factory.
```java
final Cursor cursor = loadCursor();
final List<CategoryModel> models = new ArrayList<CategoryModel>( cursor.getCount() );
if( cursor != null && cursor.moveToFirst() ) {
    do {
        final CategoryModel model = CategoryModel.FACTORY.createFromCursor( cursor );
        models.add( model );
    } while( cursor.moveToNext() );
}
if( cursor != null && !cursor.isClosed() ) {
    cursor.close();
}
```