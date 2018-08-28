Complete guide is here: [https://firebase.google.com/docs/android/setup](https://firebase.google.com/docs/android/setup)

In short:

- Add `classpath 'com.google.gms:google-services:3.2.0'` in root `build.gradle` file, inside buildscript dependencies.

- Modify `android/build.gradle` as follow:

  ```groovy
  // dependencies 
  dependencies{
    // your other dependencies..
    compile 'com.google.firebase:firebase-core:16.0.0'
    compile 'com.google.firebase:firebase-storage:16.0.1'
    compile 'com.google.firebase:firebase-auth:16.0.1'
    compile 'com.google.firebase:firebase-crash:16.0.1'
    compile 'com.google.firebase:firebase-database:16.0.1'

    // Add this if you want to use google authorization
    compile 'com.google.android.gms:play-services-auth:16.0.0'
  }

  // put following line at bottom of the file
  apply plugin: 'com.google.gms.google-services'
  ```

- Add `google-services.json` (it is a firebase android configuration file, you can download it from firebase console) at `android/google-services.json`

- That's it ! ;)