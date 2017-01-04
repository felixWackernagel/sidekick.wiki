Sidekick support annotations to generate SQL schema, pojo (plain old java objects) and contract (collection of table and column constants) based on a definition class. The goal of this feature is to speed up the development and combine the generated classes with the ContentProviderProcessor framework.

## Supported Annotations
- Contract
- Default
- NotNull
- Unique
- ForeignKey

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
|ContentValues|SQLite|
|String|TEXT|
|Boolean|INTEGER|
|Short|INTEGER|
|Integer|INTEGER|
|Long|INTEGER|
|Float|REAL|
|Double|REAL|
|Byte|BLOB|
|byte[]|BLOB|
|Null|NULL|