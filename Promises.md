Gdx-fireapp since version 2.0 has introduced promises API.  
  
The main benefit of that is: to avoid callback hell. The second one is chaining stack.  
The gdx-fireapp promises have an advantage of promises in the normal meaning like javascript promises but with some additional features like chaining. 

# Methods overview
The entry point of our Promises API is ... the `Promise` interface.

## Promise 
The best way to describe something is an example so let's go for one:
````
Promise<GdxFirebaseUser> promise = GdxFIRAuth.inst().signInAnonymously();
````
The most common methods are **then** and **fail**.
### then(Consumer)
````
promise.then(new Consumer<GdxFirebase>(){
     @Override
     public void accept(GdxFirebaseUser user){
         user.delete();
     }
});
````
### fail(BiConsumer)
````java
promise.fail(new BiConsumer<String, Throwable>(){
     @Override
     public void accept(String reason, Throwable t){
         
     }
});
````
In the default behavior when some error is caused - exception will be thrown. To change that behavior you have two options.
1. Catch failure by `promise.fail(...)` 
2. Disable exception re-throw by `promise.silentFail()`


## ListenerPromise
_ListnerPromise_ is mostly the same as Promise but it has additional method for cancellation.
````java
ListenerPromise promise = someFutureMethod.doSomething();
// We can cancel listening by promise in any moment
promise.cancel();
```` 

# Promise chaining
The best feature in gdx-fireapp promises api is chaining. Promises chaining means you are able to chain your firebase actions. You have following methods to do that: **_then(Promise)_**, **_after(Promise)_**
### then(Promise)
Let's go to the example:
````java
GdxFIRAuth.inst()
    .signInWithEmailAndPassword("badlogic_user", new char[]{'a','b','c'})
    .then(GdxFIRDatabase.inst().inReference("/test3").setValue("1111"))
    .then(new Consumer<String>(){
        @Override
        public void accept(String value){
        }
    });
````
Each 'next' promise execution will wait for the completion of the previous one.  
You can create promises chain like that also:
````java
GdxFIRDatabase.promise()
    .then(GdxFIRDatabase.inst().inReference("/test1").setValue("1111"))
    .then(GdxFIRDatabase.inst().inReference("/test2").setValue("2222"))
    .then(GdxFIRDatabase.inst().inReference("/test3").setValue("3333"))
    .then(new Consumer<Void>(){
        @Override
        public void accept(Void v){
        }
    });
````
### after(Promise)
The second way to chain promises is `after` method. It means all previous promises will start execution only when promise given as **after** argument will be done.  
Let's go to the example:
````java
GdxFIRStorage.inst()
   .downloadImage("/xxx.jpg")
   .after(GdxFIRAuth.inst().singInAnonymously())
   .then(new Consumer<TextureRegion>() {
       @Override
       public void accept(TextureRegion textureRegion) {
           img = textureRegion.getTexture();
       }
   });
````
**_Note_** -  you are able to use only one _after_ call for chain otherwise IllegalStateException will be thrown. 

## Promises subscribing
By default, gdx-fireapp subscribe each firebase action automatically but you can change that by:
````
GdxFIRApp.setAutoSubscribePromises(false);
````
After that, you need to subscribe firebase actions manually by **subscribe()** or *subscribe(Consumer)* method.
Look at the example:  
````
 GdxFIRStorage.inst()
              .upload(FILE_PATH, FILE_VALUE.getBytes())
              .subscribe(new Consumer()...);
````


