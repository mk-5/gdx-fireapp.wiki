## Analytics 

Log button tap event

```java
Map<String, String> params = new HashMap<String, String>();
params.put(AnalyticsParam.CONTENT_TYPE, "button");
params.put(AnalyticsParam.ITEM_ID, "my super button");
GdxFIRAnalytics.instance().logEvent(AnalyticsEvent.SELECT_CONTENT, params);
```



## Auth

Sign-in anonymously 

```java
GdxFIRAuth.inst().signInAnonymously().then(new Consumer<GdxFirebaseUser>() {
  @Override
  public void accept(GdxFirebaseUser user) {
    // Do something with the current user.
    String userDisplayName = user.getUserInfo().getDisplayName();
  }
}).fail(new BiConsumer<String, Throwable>() {
    @Override
    public void accept(String s, Throwable throwable) {
    }
});
```

Sign-in via token

```java
GdxFIRAuth.inst().signInWithToken("abcde");
```

Sign-in with email and password

```java
GdxFIRAuth.inst().signInWithEmailAndPassword("email", new char[] {'p','a','s','s','1','2','3'})
```

Create a user with email and password

```java
GdxFIRAuth.inst().createUserWithEmailAndPassword("email", new char[] {'p','a','s','s','1','2','3'});
```

Sign-in via Google

```java
GdxFIRAuth.inst().google().signIn();
```

## User menage

````java
GdxFirebaseUser user = GdxFIRAuth.instance().getCurrentUser();

// Update the email
user.updateEmail("new-email@com").then(new Consumer<GdxFirebaseUser>() {
  @Override
  public void accept(GdxFirebaseUser user) {
    // Do something with the current user.
    String userDisplayName = user.getUserInfo().getDisplayName();
  }
})

// Send email verification
user.sendEmailVerification().then(new Consumer<Void>() {
  @Override
  public void accept(Void v) {
  }
})

// Update the password
user.updatePassword(new char[] {'n', 'e', 'w', 'p', 'a', 's', 's'});

// Delete 
user.delete();

// Reload 
user.reload();

// Send password reset email
GdxFIRAuth.inst()
.sendPasswordResetEmail("bob@com.pl")
.fail(new BiConsumer<String, Throwable>() {
    @Override
    public void accept(String s, Throwable throwable) {

    }
});
````

## Storage

Download byte data:

```java
GdxFIRStorage.inst()
.download("/file.data", Long.MAX_VALUE)
.then(new Consumer<byte[]>() {
  @Override
  public void accept(byte[] data) {
  }
})
```

Download texture:

```java
GdxFIRStorage.inst()
.downloadImage("/img.png")
.then(new Consumer<TextureRegion>() {
  @Override
  public void accept(TextureRegion region) {
      // Do something with a region.
      // ....
      // Remember to dispose texture when you done! (now or later)
      region.getTexture().dispose();
  }
})
```

If your storage requires authorisation do not forget about it, more info [here](https://firebase.google.com/docs/storage/security/). 



## Real-time Database

Sample database usage, with following POJO class

```java
public class User{
  public String username;
  public String email;
  public User(){}
  public User(String username, String email){
    this.username = username;
    this.email = email;
  }
}
```

Put into database:

```java
GdxFIRDatabase.inst()
    .inReference("users)
    .push()
    .setValue(new User("Bob", "bob@bob.com"));
```

Listen for data change:

```java
GdxFIRDatabase.inst()
    .inReference("users/"+userId)
    .onDataChange(User.class)
    .then(new Consumer<User>() {
        @Override
        public void accept(User user) {
        }
})
```

Listen for child events:

```java
GdxFIRDatabase.inst()
    .inReference("users")
    .onChildChange(List.class, ChildEventType.ADDED, ChildEventType.REMOVED)
    .then(new Consumer<List<User>>() {
        @Override
        @MapConversion(User.class)
        public void accept(List<User> user) {
        }
})
```

Read a list:

```java
GdxFIRDatabase.inst().inReference("users")
    .filter(FilterType.LIMIT_FIRST, 5)
    .readValue(List.class)
    .then(new Consumer<List<User>>() {
        @Override
        public void accept(List<User> user) {
        }
})
```

When you want to fetch a list of POJO's from the database you should use **@MapConversion** annotation to tell the API what type do you expect instead of Map inside the list, you can read more about it here: [Database POJO Conversion wiki](https://github.com/mk-5/gdx-fireapp/wiki/Database-POJO-Conversion).



## Crash reporting

Any custom errors or logs you can report as follow:

```java
GdxFIRCrash.inst().log("i'm custom log.")
```