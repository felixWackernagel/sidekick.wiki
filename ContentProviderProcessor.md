> "Add a ContentProvider to your app without all the boilerplate code. Write less and transparent code."
### 0. Setup all constants
```java
public class ProjectConstants {
    public static final String AUTHORITY = "your.app.package";
    public static final String DATABASE_NAME = "myapp.db";
    public static final int DATABASE_VERSION = 1;
}
```

### 1. Create your first database table
```java
public class CategoryContract extends TableContract {
    public static final String TABLE = "categories";

    public static final String COLUMN_NAME = "name";

    public static final String[] PROJECTION = new String[] {
        COLUMN_ID,
        COLUMN_NAME
    };

    public static final Uri CONTENT_URI = Uri.parse("content://" + ProjectConstants.AUTHORITY + "/" + TABLE);

    @Override
    public void onCreate(SQLiteDatabase db) {
        db.execSQL(
                "create table if not exists " + TABLE + "("
                + COLUMN_ID + " integer primary key autoincrement, "
                + COLUMN_NAME + " text"
                + ");"
        );
    }

    @Override
    public void onUpgrade(SQLiteDatabase db, int oldVersion, int newVersion) {
    }

    @Override
    public String getTable() {
        return TABLE;
    }
}
```

### 2. Create your ContentProvider
```java
public class MyAppContentProvider extends ContractContentProvider
{
    private List<SQLiteTable> tables;

    public MyAppContentProvider ()
    {
        super(ProjectConstants.AUTHORITY);
        addContract(new CategoryContract());
    }

    @NonNull
    @Override
    public SQLiteOpenHelper onCreateSQLiteOpenHelper()
    {
        final List<SQLiteTable> tables = new ArrayList<>();
        tables.add( new CategoryContract() );

        return new SQLiteTableOpenHelper(
                getContext(),
                ProjectConstants.DATABASE_NAME,
                null,
                ProjectConstants.DATABASE_VERSION,
                tables );
    }
}
```

### 3. Make your ContentProvider accessable
```xml
<?xml version="1.0" encoding="utf-8"?>
<manifest ...>
    <application ...>
        ...
        <provider
            android:authorities="your.app.package"
            android:name=".MyAppContentProvider " />

    </application>

</manifest>
```

### 4. Fetch all data with a Loader
```java
@Override
public Loader<Cursor> onCreateLoader(int id, Bundle args) {
    return new CursorLoader( context, CategoryContract.CONTENT_URI, CategoryContract.PROJECTION, null, null, null );
}
```

### 5. User your loaded data
```java
@Override
public void onLoadFinished(Loader<Cursor> loader, Cursor data ) {
    if( data != null ) {
        if( !data.moveToFirst() ) {
            text.setText( "Empty categories table." );
        } else {
            do {
                // the cursor columns are defined by our projection
                // so skip index loading and use them like defined before
                long id = data.getLong( 0 );
                String name = data.getString( 1 );
            } while( data.moveToNext() );
        }
    }
}
```