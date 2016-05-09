> "Add a ContentProvider to your app without all the boilerplate code. Write less and transparent code."

## Basic Setup

### 1. Define important constants
```java
public class ProjectConstants {
    public static final String AUTHORITY = "your.app.package";
    public static final String DATABASE_NAME = "myapp.db";
    public static final int DATABASE_VERSION = 1;
}
```

### 2. Create the first database table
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
> **Convention:** Centralise table, columns and uri as constants in this class.

### 3. Create your ContentProvider
```java
public class MyAppContentProvider extends ContractContentProvider
{
    public MyAppContentProvider ()
    {
        super(ProjectConstants.AUTHORITY, ProjectConstants.DATABASE_NAME, ProjectConstants.DATABASE_VERSION);
        addContract(new CategoryContract());
    }
}
```

### 4. Make your ContentProvider accessable to your app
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

### 5. Use a loader to fetch your data
```java
@Override
public Loader<Cursor> onCreateLoader(int id, Bundle args) {
    return new CursorLoader( context, CategoryContract.CONTENT_URI, CategoryContract.PROJECTION, null, null, null );
}
```

### 6. Do something with the result
```java
@Override
public void onLoadFinished(Loader<Cursor> loader, Cursor data ) {
    if( data != null ) {
        if( !data.moveToFirst() ) {
            text.setText( "Empty categories table." );
        } else {
            do {
                long id = data.getLong( 0 );
                String name = data.getString( 1 );
            } while( data.moveToNext() );
        }
    }
}
```
> **Note:** The Cursor columns are defined by the previous used projection. Skip index searching because we know the order already.

## Joins

### 1. Create a second database table
```java
public class ItemContract extends TableContract {
    public static final String TABLE = "items";

    public static final String COLUMN_NAME = "name";
    public static final String COLUMN_CATEGORY_ID = "category";

    public static final String[] PROJECTION = new String[] {
        COLUMN_ID,
        COLUMN_NAME,
        COLUMN_CATEGORY_ID
    };

    public static final Uri CONTENT_URI = Uri.parse("content://" + ProjectConstants.AUTHORITY + "/" + TABLE);

    @Override
    public void onCreate(SQLiteDatabase db) {
        db.execSQL(
                "create table if not exists " + TABLE + "("
                + COLUMN_ID + " integer primary key autoincrement, "
                + COLUMN_NAME + " text,"
                + COLUMN_CATEGORY_ID + " integer default 0"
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
### 2. Create a join of the both existing contracts
```java
public class CategoryItemJoin implements JoinContract
{
    public static final Uri CONTENT_URI = Uri.parse("content://" + ProjectConstants.AUTHORITY + "/" + 
        CategoryContract.TABLE + "/" + ItemContract.TABLE );

    public static String[] JOIN_PROJECTION = new String[] {
        CategoryContract.TABLE + "." + CategoryContract.COLUMN_ID,
        CategoryContract.TABLE + "." + CategoryContract.COLUMN_NAME,

        ItemContract.TABLE + "." + ItemContract.COLUMN_ID,
        ItemContract.TABLE + "." + ItemContract.COLUMN_NAME,
        ItemContract.TABLE + "." + ItemContract.COLUMN_CATEGORY_ID
    };

    public String[] getTables()
    {
        return new String[] { CategoryContract.TABLE, ItemContract.TABLE };
    }

    public String getJoinStatement()
    {
        return CategoryContract.TABLE + " INNER JOIN " + ItemContract.TABLE + " ON " + CategoryContract.TABLE + "." + 
            CategoryContract.COLUMN_ID + "=" + " ItemContract.TABLE + "." + ItemContract.COLUMN_CATEGORY_ID;
    }
}
```
### 3. Add the new contracts to your provider
```java
public class MyAppContentProvider extends ContractContentProvider
{
    public MyAppContentProvider ()
    {
        ...
        addContract(new ItemContract());
        addContract(new CategoryItemJoin());
    }
}
```
### 4. Use a loader to fetch your data
```java
@Override
public Loader<Cursor> onCreateLoader(int id, Bundle args) {
    return new CursorLoader( 
        context, 
        ContentUris.withAppendedId( CategoryItemJoin.CONTENT_URI, itemId), 
        CategoryItemJoin.PROJECTION, 
        null, 
        null, 
        null );
}
```