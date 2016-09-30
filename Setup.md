Follow these instructions:

Add the following lines to your `build.gradle`, replacing X.Y.Z by the [latest version](https://github.com/maxirosson/jdroid-java-webapp/releases/latest)

    repositories {
      mavenCentral()
    }
    dependencies {
      compile 'com.jdroidframework:jdroid-java-webapp:X.Y.Z'
    }

## Jdroid Gradle Plugin

### Versioning

The plugin will automatically generate the project version following the semantic versioning guidelines.

In order to configure the version, you need to define 4 properties before the plugin apply. 

The following example will generate project version "1.2.3-SNAPSHOT"

    ext.VERSION_MAJOR = 1
    ext.VERSION_MINOR = 2
    ext.VERSION_PATCH = 3
    ext.VERSION_CLASSIFIER = "SNAPSHOT"

    apply plugin: 'com.jdroid.java.webapp'

