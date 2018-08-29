Firebase Crash Reporting will be unavailable after 9 September 2018. Crash reporting is available via Crashlytics and Fabric. If you need it you should read this wiki page.  

To use crash reporting feature in your project you should install crashlytics into it. You will need Fabric.io account also. Look at the following guide for android and ios.

## Android  
**1. Add the fabric and the crashlytics to `build.gradle`:**
````
buildscript {
  repositories {
    maven { url 'https://maven.fabric.io/public' }
  }

  dependencies {
    classpath 'io.fabric.tools:gradle:1.+'
  }
}

project(":android") {
    apply plugin: "android"
    // Put fabric after android plugin - this is important.
    apply plugin: 'io.fabric'
    // ...
    dependencies {
       compile 'com.crashlytics.sdk.android:crashlytics:2.9.5'
    }
}

````
**2. Add your api key and the internet permission to the `AndroidManifest.xml`** (you can find more info here [https://fabric.io/kits/android/crashlytics/install](https://fabric.io/kits/android/crashlytics/install) ):
````xml
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android">
  <application
      android:allowBackup="true"
      android:icon="@mipmap/ic_launcher"
      android:label="@string/app_name"
      android:theme="@style/AppTheme" >
      <activity android:name=".MainActivity" android:label="@string/app_name" >
        <intent-filter>
          <action android:name="android.intent.action.MAIN" />
          <category android:name="android.intent.category.LAUNCHER" />
        </intent-filter>
      </activity>
      <meta-data
          android:name="io.fabric.ApiKey"
          android:value="YOUR_API_KEY"
      />
  </application>
  <uses-permission android:name="android.permission.INTERNET" />
</manifest>
````
**3. Initialize Fabric:**
````java
GdxFIRCrash.instance().initialize();
````

You should see the app inside Fabric console after first successful build.


## iOS
**1. Add Fabric and Crashlytics to the `Podfile` and remove `'Firebase/Crash'` if you have it.**
  ````
  pod 'Firebase/Crash' // this should go out

  pod 'Fabric', '~> 1.7.11'
  pod 'Crashlytics', '~> 3.10.7'
  ````
  Then run: 
````
`pod install`
````
  
  
**2. Add your api key to the Info.plist:**
````
  <key>Fabric</key>
  <dict>
    <key>APIKey</key>
    <string>YOUR_API_KEY</string>
    <key>Kits</key>
    <array>
      <dict>
        <key>KitInfo</key>
        <dict/>
        <key>KitName</key>
        <string>Crashlytics</string>
      </dict>
    </array>
  </dict>
````
**3. Open the xcode project and add a new script build phase.**  _(source: [https://firebase.google.com/docs/crashlytics/get-started](https://firebase.google.com/docs/crashlytics/get-started))_  
- Open your project in Xcode, and select its project file in the Navigator.  
- Select your main build target from the **Select a project or target** dropdown.  
- Open the target's **Build Phases** tab.  
- Click **+ Add a new build phase**, and select **New Run Script Phase**.  
- Add the following line to the **Type a script...** text box:  
````
"${PODS_ROOT}/Fabric/run" YOUR_API_KEY YOUR_BUILD_SECRET
````
\* - you can find it here: [https://fabric.io/kits/ios/crashlytics/install](https://fabric.io/kits/ios/crashlytics/install)

**4. Initialize Fabric:**
````java
GdxFIRCrash.instance().initialize();
````

You should see the app inside Fabric console after first successful build.

## GWT

Crash reporting is unavailable in the firebase web api.