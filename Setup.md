Follow these instructions:

[[Common Gradle Setup]]

Add the following dependency to your `build.gradle`:

    dependencies {
      compile 'com.jdroidframework:jdroid-javaweb:X.Y.Z'
    }

Replace all the X.Y.Z by the [latest jdroid version](https://github.com/maxirosson/jdroid/releases/latest)

## Jdroid Gradle Plugin

If you want to use the Jdroid Gradle Plugin add the following line

    apply plugin: 'com.jdroid.javaweb'

### Versioning

The plugin will automatically generate the project version following the semantic versioning guidelines.

In order to configure the version, you need to define 4 properties before the plugin apply. 

The following example will generate project version "1.2.3-SNAPSHOT"

    ext.VERSION_MAJOR = 1
    ext.VERSION_MINOR = 2
    ext.VERSION_PATCH = 3
    ext.VERSION_CLASSIFIER = "SNAPSHOT"

    apply plugin: 'com.jdroid.android.javaweb'

