Apple authorization has few additional steps to done. 

## Android
1. Not supported yet

## RoboVM
1. Add AuthenticationServices framework
2. Create Entitlements.plist file, and add it under `ios/data/Entitlements.plist`
```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
	<key>com.apple.security.get-task-allow</key>
	<true/>
	<key>com.apple.developer.applesignin</key>
	<array>
		<string>Default</string>
	</array>
</dict>
</plist>
```
3. Add it into your `robovm.xml`
```
    <iosEntitlementsPList>data/Entitlements.plist</iosEntitlementsPList>
```

The original tutorial for that is here: [https://firebase.google.com/docs/auth/ios/apple-signin](https://firebase.google.com/docs/auth/ios/apple-signin) 

## GWT
Not supported yet

## Examples
````
GdxFIRAuth.inst().apple().signIn().then(new Consumer() {
    @Override
    public void accept(GdxFirebaseUser gdxFirebaseUser) {
        
    }
});
````
````
GdxFIRAuth.inst().apple().signOut();
````