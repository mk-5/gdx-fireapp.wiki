***NOTE!*** *Firebase Crash Reporting will be unavailable after 9 September 2018. Crash reporting should be done by Crashlytics and Fabric. Read [this Crashlytics wiki page](https://github.com/mk-5/gdx-fireapp/wiki/Crashlytics) if you need it*

Complete guide is here: [https://firebase.google.com/docs/android/setup](https://firebase.google.com/docs/android/setup)

In short:

- Add google maven repository: 
  ````groovy
  repositories {
    maven { url 'https://maven.google.com' } 
    // or just google() - it's depends on your build tools version
  }
  ````

- Add the google-services classpath to the `buildscript`: 

  ````groovy
  buildscript{
    // ...
    dependencies {
       classpath 'com.google.gms:google-services:4.2.0'
    }
  }
  ````

- Modify `android/build.gradle` as follow:

  ```groovy
  // dependencies 
  dependencies{
    // your other dependencies..
    compile "pl.mk5.gdx-fireapp:gdx-fireapp-android:1.9.3"

    compile 'com.google.firebase:firebase-core:16.0.0'
    compile 'com.google.firebase:firebase-storage:16.0.1'
    compile 'com.google.firebase:firebase-auth:16.0.1'
    compile 'com.google.firebase:firebase-database:16.0.1'

    // Add this if you need google authorization
    compile 'com.google.android.gms:play-services-auth:16.0.0'
  }

  // put following line at bottom of the file
  apply plugin: 'com.google.gms.google-services'
  ```
  If you have a problem with google dependencies the google maven repository is probably missing. You should add it then.
  ````groovy
  repositories {
     maven { url 'https://maven.google.com' }
     // or google() depends of your gradle version.
  }
  ````

- Add `google-services.json` (it is a firebase android configuration file, you can download it from firebase console) at `android/google-services.json`

- That's it ! ;)