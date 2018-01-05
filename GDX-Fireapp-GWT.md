GDX Fireapp GWT Api makes available following modules:

- Realtime Database
- Storage
- Authorization

Others modules like Firebase Analytics is only for mobile purpose so when you calls some of these methods on GWT platform - nothing will happen.



## Configuration

Gradle dependencies:
```
compile "pl.mk5.gdx-fireapp:gdx-fireapp-html:1.1.1"
```

First of all you need to put firebase web config inside your app. To do that please create following .html  file inside your assets directory: `android/assets/firebase-config.html` and copy&paste configuration from firebase console. It should looks like this:

```html
<script src="https://www.gstatic.com/firebasejs/4.4.0/firebase.js"></script>
<script>
  // Initialize Firebase
  var config = {
    apiKey: "",
    authDomain: "",
    databaseURL: "",
    projectId: "",
    storageBucket: "",
    messagingSenderId: ""
  };
  firebase.initializeApp(config);
</script>
```

To use GdxFireapp inside your project please add following gwt configuration to yours GdxDefinition.gwt.xml file:

```
 <inherits name='gdxfireapp_gwt'/>
```



## Reflection

GWT can make many problems with reflection. When you can't run your application in superDev mode becouse of reflection - try to use newset libgdx version for ex. `1.9.7-SNAPSHOT`, if that does not help try to compile your app by:

```shell
./gradlew html:dist
```

`html:dist` is also only way to look at IReflectionCache erros in LibGDX. (as far as i know). Reflection erros you can possibile see looks like this:

```
Can't find type xxx for name "mk.gdx.firebase.xxx"
```





## Database

Because of missing `ParametrizedType` on  gwt there are two additional rules when you dealing with callbacks and you need to retrive some data with nested generic type. (ex. `Callback<ArrayList<User>>` or `Callback<HashMap<String,User>>`)

1. Every callback must be separated class and should be added to reflection inside yours .gwt.xml configuration file.
2. The callback method must have `mk.gdx.firebase.annotations.NestedGenericType` annotation with nested class literal as argument.


Here is example of valid declaration:
```java
public class MyCallback implements DataCallback<ArrayList<User>>{
    @NestedGenericType(User.class)
    @Override public void onData(ArrayList<User> data)
    {
        // do some stuff
    }
    // ...
}
```
And inside yours .gwt.xml file:

```xml
<extend-configuration-property name="gdx.reflect.include" value="com.somepacakge.MyCallback" />
<extend-configuration-property name="gdx.reflect.include" value="com.somepacakge.User" />
```

!!! - Remember to use not-abstract types as callback return type. This type is used for creating instance of returned object. So instead of `DataCallback<List<User>>` should be `DataCallback<ArrayList<User>>` .

Generally you should use List and Map for retrieving collection of data.



## Storage

First of all check if your Firebase storage allows downloading resources from not-browser origin. To allow that you need to add `cors.json` configuration to your bucket. You can read more here: https://firebase.google.com/docs/storage/web/download-files#cors_configuration .

In short: 

1. Download/setup gsutils (if you do not have it)

2. Create following `cors.json` file:

   ````json
   [
     {
       "origin": ["*"],
       "method": ["GET"],
       "maxAgeSeconds": 3600
     }
   ]
   ````

3. Open terminal in directory where you created `cors.json`.

   ```sh
   gsutil config -b # here it'll open browser and will ask you for authorization
   # then creates .boto file with required credentials
   gsutil cors set cors.json gs://your-bucket.appspot.com # here you should replace your-bucket.appspot.com with your bucket url, you can find it in firebase configuration
   ```


##### Downloading image

Because GWT has some limitation in Pixmap api it is not possible to create image by:

```java
ImageHelper.createTextureFromBytes(byte[] bytes)
```

you should use this method:

```java
GdxFIRStorage.instance().downloadImage(String path, final DownloadCallback<TextureRegion> callback)
```
or this method:  `ImageHelper.createTextureFromBytes(byte[] bytes, Consumer<TextureRegion>)`

