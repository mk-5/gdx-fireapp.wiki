Supported platforms: Android&iOS

Firebase feature: https://firebase.google.com/docs/reference/android/com/google/firebase/database/OnDisconnect

Examples:

```
GdxFIRDatabase.inst()
    .inReference("/abc")
    .onDisconnect()
    .setValue("ON_DISCONNECT")
    .then(new Consumer<Void>() {
        @Override
        public void accept(Void unused) {
            // succcess!
        }
    });
```

```
GdxFIRDatabase.inst()
    .inReference("/abc")
    .onDisconnect()
    .removeValue();

GdxFIRDatabase.inst().goOffline();
```

```
GdxFIRDatabase.inst().goOnline();

GdxFIRDatabase.inst()
    .inReference("/abc")
    .onDisconnect()
    .cancel();
```