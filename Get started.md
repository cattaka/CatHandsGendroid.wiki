# Get started
Following is configuration for Android Studio and Eclipse.

## Go with Android Studio
### Configure your build.gradle.
Add following configuration.
```
def CHGVersion = 'XXX'
dependencies {
    apt 'net.cattaka:cathandsgendroid-apt:$CHGVersion'
    compile 'net.cattaka:cathandsgendroid-core:$CHGVersion'
}
```

### Annotation processor Gradle plugin
Recently, there some approach of the enabling APT. If you already use other approach, this is not needed.
You can use the [android-apt](https://bitbucket.org/hvisser/android-apt) Gradle plugin to use APT on Android Studio.
```
apply plugin: 'com.neenbedankt.android-apt'
apt {
    arguments {
        androidManifestFile variant.processResources.manifestFile
        resourcePackageName 'com.myproject.package'
    }
}
buildscript {
    repositories {
        jcenter()
    }
    dependencies {
        classpath 'com.android.tools.build:gradle:0.12.2'
        classpath 'com.neenbedankt.gradle.plugins:android-apt:1.4'
    }
}
```

## Go with Eclipse(ADT)


