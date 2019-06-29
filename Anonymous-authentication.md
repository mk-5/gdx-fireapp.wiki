```java
class AnonymousAuthenticationExample {

    void action() {
        // Remember to call GdxFIRApp.inst().configure(); first

        GdxFIRAuth.inst().signInAnonymously().then(new Consumer<GdxFirebaseUser>() {
            @Override
            public void accept(GdxFirebaseUser gdxFirebaseUser) {
                success();
            }
        }).fail(new BiConsumer<String, Throwable>() {
            @Override
            public void accept(String s, Throwable throwable) {
                Gdx.app.error("LOG_TAG", s, throwable);
            }
        });
    }

}
```