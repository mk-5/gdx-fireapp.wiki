```java
class CreateUserExample {

    @Override
    void action() {
        GdxFIRAuth.inst()
                .createUserWithEmailAndPassword(USER, new String(PASSWORD).toCharArray())
                .then(new Consumer<GdxFirebaseUser>() {
                    @Override
                    public void accept(GdxFirebaseUser gdxFirebaseUser) {
                        success();
                    }
                })
                .fail(new BiConsumer<String, Throwable>() {
                    @Override
                    public void accept(String s, Throwable throwable) {
                        if( s.contains("The email address is already in use by another account") ){
                            GdxFIRAuth.inst().getCurrentUser().delete().subscribe();
                            success();
                        }
                    }
                });
    }

}
```