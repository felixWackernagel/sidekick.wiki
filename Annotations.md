Sidekick support annotations to generate SQL schema, pojo (plain old java objects) and contract (collection of table and column constants) based on a definition class. The goal of this feature is to speed up the development and combine the generated classes with the ContentProviderProcessor framework.

## Example
```
@Contract(authority = "com.android.example")
class Foo {    
    @NotNull
    @Default("example")
    String bar;
}
```

```
public class FooContract extends TableContract {
  public static final String TABLE = "foo";

  public static final String COLUMN_BAR = "bar";

  public static final String[] PROJECTION = {
  	COLUMN_ID,
  	COLUMN_BAR
  };

  public static final Uri CONTENT_URI = Uri.parse( "content://com.android.example/" + TABLE );

  @Override
  public String getTable() {
    return TABLE;
  }

  @Override
  public void onCreate(final SQLiteDatabase db) {
    db.execSQL( "CREATE TABLE IF NOT EXISTS 'foo' ("
    	 + "'_id' INTEGER CONSTRAINT '_id_pk' PRIMARY KEY AUTOINCREMENT, "
    	 + "'bar' TEXT CONSTRAINT 'bar_not_null' NOT NULL CONSTRAINT 'bar_default' DEFAULT example"
    	 + ");" );
  }

  @Override
  public void onUpgrade(final SQLiteDatabase db, final int oldVersion, final int newVersion) {
  }
}
```

```
public class FooModel {
  public static final ObjectCreator<FooModel> FACTORY = new ObjectCreator<FooModel>() {
    @Override
    public FooModel createFromCursor(final Cursor cursor) {
      return new FooModel(
      	cursor.getLong( 0 ),
      	cursor.getString( 1 )
      );
    }
  };

  private final long id;

  private final String bar;

  public FooModel(final long id, @NonNull final String bar) {
    this.id = id;
    this.bar = bar;
  }

  public long getId() {
    return id;
  }

  @NonNull
  public String getBar() {
    return bar;
  }

  @Override
  public String toString() {
    return "FooModel(" +
        "id=" + id +
        ", bar=" + bar +")";
  }

  @Override
  public boolean equals(Object obj) {
    if( this == obj ) return true;
    if( obj == null || getClass() != obj.getClass() ) return false;
    FooModel other = (FooModel) obj;
    return ObjectsCompat.equals( id, other.getId() )
    	&& ObjectsCompat.equals( bar, other.getBar() );
  }

  @Override
  public int hashCode() {
    return ObjectsCompat.hash( id, bar );
  }

  public static class Builder {
    private final ContentValues values;

    public Builder() {
      this.values = new ContentValues();
    }

    public Builder(@NonNull final ContentValues values) {
      this.values = values;
    }

    public Builder setBar(@NonNull final String bar) {
      values.put( FooContract.COLUMN_BAR, bar );
      return this;
    }

    @NonNull
    public ContentValues build() {
      return values;
    }
  }
}
```

## Supported Annotations
<table>
<tr>
<th>Name</th>
<th>Role</th>
</tr>
<tr>
<td>Contract</td>
<td>Identifier for Sidekick</td>
</tr>
<tr>
<td>Default</td>
<td rowspan="5">SQLite Constraint</td>
</tr>
<tr>
<td>NotNull</td>
</tr>
<tr>
<td>Unique</td>
</tr>
<tr>
<td>Check</td>
</tr>
<tr>
<td>ForeignKey</td>
</tr>
</table>

## Add dependencies
build.gradle (Project):
```
buildscript {
    ...
    dependencies {
       ...
       classpath 'com.neenbedankt.gradle.plugins:android-apt:1.8'
    }
}
```

build.gradle (Module):
```
apply plugin: 'com.neenbedankt.android-apt'
...
dependencies {
    ...
    compile 'de.wackernagel.android:sidekick:1.3.7'
    compile 'de.wackernagel.android:sidekick-annotations:0.2.0'
    apt 'de.wackernagel.android:sidekick-processor:0.2.0'
}
```
## Type Mappings
The direct limitations are set by the ContentValues class because this is the transport object between your app and the ContentProvider through the ContentResolver.

<table>
<tr>
<th>ContentValues</th>
<th>SQLite</th>
</tr>
<tr>
<td>String</td>
<td>TEXT</td>
</tr>
<tr>
<td>Boolean<br>1 (true) 0 (false)</td>
<td rowspan="4">INTEGER</td>
</tr>
<tr>
<td>Integer</td>
</tr>
<tr>
<td>Short</td>
</tr>
<tr>
<td>Long</td>
</tr>
<tr>
<td>Float</td>
<td rowspan="2">REAL</td>
</tr>
<tr>
<td>Double</td>
</tr>
<tr>
<td>Byte</td>
<td rowspan="2">BLOB</td>
</tr>
<tr>
<td>byte[]</td>
</tr>
<tr>
<td>null</td>
<td>NULL</td>
</tr>
</table>

But you can use type conversion. For example the Boolean type can be converted to an Integer like in the table above. But here comes again a limitation. You can pass a Boolean to a ContentValue which is stored as Integer in the database but your can't read a Boolean from Cursor. You need to read a Integer from Cursor and check for 1 or 0. The limitation is the readablility of conversion. You can overcome this limit with the help of Sidekick. By using the annotations, sidekick generates you a:

- Contract (SQLite schema and constants)
- Model (POJO which represents your table)
- ObjectFactory (To create a Model from a Cursor)
- and a Builder (To create a ContentValue based on your Model structure)

Here are some special java types and their sqlite type:

<table>
<tr>
<th>Java Type</th>
<th>SQLite</th>
<th>Note</th>
</tr>
<tr>
<td>Date</td>
<td>TEXT</td>
<td>Format: YYYY-MM-DD HH:MM:SS.SSS</td>
</tr>
<tr>
<td>Boolean</td>
<td>INTEGER</td>
<td>1 (true), 0 (false)</td>
</tr>
</table>