Sidekick support annotations to generate SQL schema, pojo (plain old java objects) and contract (collection of table and column constants) based on a definition class. The goal of this feature is to speed up the development and combine the generated classes with the ContentProviderProcessor framework.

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