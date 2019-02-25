Gdx-fireapp since version 2.0 has introduced promises API.  
  
The main benefit of that is: to avoid callback hell. The second one is chaining stack.  
The gdx-fireapp promises have an advantage of promises in the normal meaning like javascript promises but with some additional features like chaining. 

## Methods overview
The entry point of our Promises API is ... the `Promise` interface.

### Promise 
The best way to describe something is an example so let's go for one:
````
Promise<GdxFirebaseUser> promise = GdxFIRAuth.inst().signInAnonymously();
````
The most common methods are **then** and **fail**.
#### then
````
promise.then(new Consumer<GdxFirebase>(){
     @Override
     public void accept(GdxFirebaseUser user){
         user.delete();
     }
});
````
#### fail
````java
promise.fail(new BiConsumer<String, Throwable>(){
     @Override
     public void accept(String reason, Throwable t){
         
     }
});
````
In the default behaviour when some error is cause -exception will be thrown. If you don't want that you have two options.
1. Catch fail by `promise.fail(...)` 
2. Disable exception re-throw by `promise.silentFail()`


### ListenerPromise
_ListnerPromise_ is mostly the same as Promise but it has additional method for cancellation.
````java
ListenerPromise promise = someFutureMethod.doSomething();
// We can cancel promise execution in any moment
promise.cancel();
```` 

## Promise chaining
The most helpful thing in gdx-fireapp promises api is chaining. Promises chaining means you are able to chain yours firebase actions.  
Let's go to the other example:
````java
GdxFIRDatabase.inst()
    .inReference("/test")
    .setValue("1234")
    .then(GdxFIRDatabase.inst().inReference("/test2").setValue("5678"))
    .then(GdxFIRDatabase.inst().inReference("/test3").setValue("1111"))
    .then(new Consumer<String>(){
        @Override
        public void accept(String value){
        }
    });
````
Each 'next' promise execution will wait for the completion of the previous one.  
The second way to chain promises  is `after` method, let's take a look:
````
GdxFIRStorage.inst()
   .downloadImage("/xxx.jpg")
   .after(GdxFIRAuth.inst().singInAnonymously())
   .then(new Consumer()...)
````
The `after` means: all previous promises will start execution after given promise