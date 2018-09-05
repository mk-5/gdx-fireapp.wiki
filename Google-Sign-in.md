Google authorization has few additional steps to done. 

## Android
1. Add google auth library to gradle dependencies  
`compile 'com.google.android.gms:play-services-auth:16.0.0'`
2. Add your sha1 fingerprint to firebase console. `./gradlew signingReport` will show you your current fingerprints. More info [here](https://stackoverflow.com/a/44506538).

## iOS
1. Install the 'GoogleSignIn' pod:  
`pod 'GoogleSignIn'`
2. Add custom URL schemes to your Xcode project. 
- Open your project configuration: double-click the project name in the left tree view. Select your app from the TARGETS section, then select the Info tab, and expand the URL Types section.
- Click the + button, and add a URL scheme for your reversed client ID. To find this value, open the GoogleService-Info.plist configuration file, and look for the REVERSED_CLIENT_ID key. Copy the value of that key, and paste it into the URL Schemes box on the configuration page. Leave the other fields blank.   
  
The original tutorial for that is here: [https://firebase.google.com/docs/auth/ios/google-signin](https://firebase.google.com/docs/auth/ios/google-signin) (pt 2.1)

## GWT
The web platform is quite different so you can use some special configuration if you need it.
````
// Use this if your app should always show up the google accounts list
GdxFIRAuthHtml.setGoogleAuthAlwaysPromptForAccount(true);

// Use this if you prefer popup authorization - it is default behaviour
GdxFIRAuthHtml.setGoogleAuthViaPopup(true);

// Use this if you prefer redirect authorization
GdxFIRAuthHtml.setGoogleAuthViaRedirect(true);
````

## Examples
````
GdxFIRAuth.instance().google().signIn(new AuthCallback() {
  @Override
  public void onSuccess(GdxFirebaseUser user) {
    // Do something
  }

  @Override
  public void onFail(Exception e) {
  }
});
````
````
GdxFIRAuth.instance().google().signOut(new SignOutCallback() {
  @Override
   public void onSuccess() {
    // Do something
  }

  @Override
  public void onFail(Exception e) {
  }
});
````