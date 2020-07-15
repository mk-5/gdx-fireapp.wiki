```java
class DatabaseListenExample {

    @Override
    void action() {
        ListenerPromise<String> listener = GdxFIRDatabase.inst()
                .inReference("/some-ref")
                .onDataChange(String.class)
                .after(GdxFIRAuth.inst().signInAnonymously())
                .thenListener(new Consumer<String>() {
                    @Override
                    public void accept(String s) {
                        Gdx.app.log("App", "new value: " + s);
                    }
                });
        // ....
        // you can cancel it later
        listener.cancel();
    }

}
```