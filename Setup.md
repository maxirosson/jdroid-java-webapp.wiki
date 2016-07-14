Follow these instructions:

[Common Gradle Setup](https://github.com/maxirosson/jdroid/wiki/Common-Gradle-Setup)

Add the following dependency to your `build.gradle`, replacing X.Y.Z by the [latest version](https://github.com/maxirosson/jdroid-java-webapp/releases/latest)

    dependencies {
      compile 'com.jdroidframework:jdroid-java-webapp:X.Y.Z'
    }

## Jdroid Gradle Plugin

If you want to use the Jdroid Gradle Plugin add the following line

    apply plugin: 'com.jdroid.java.webapp'

### Versioning

The plugin will automatically generate the project version following the semantic versioning guidelines.

In order to configure the version, you need to define 4 properties before the plugin apply. 

The following example will generate project version "1.2.3-SNAPSHOT"

    ext.VERSION_MAJOR = 1
    ext.VERSION_MINOR = 2
    ext.VERSION_PATCH = 3
    ext.VERSION_CLASSIFIER = "SNAPSHOT"

    apply plugin: 'com.jdroid.java.webapp'

