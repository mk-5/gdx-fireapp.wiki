```java
class CreateUserExample {

    @Override
    void action() {
        GdxFIRAuth.inst().signInWithToken(new String("123"))
        .then(new UserConsumer());
    }

}

class UserConsumer implements Consumer<GdxFirebaseUser> {

    @Override
    public void accept(GdxFirebaseUser user) {
        // Update an user email
        gdxFirebaseUser.updateEmail("bob@example.com")
        .then(user.reload())
        .then(user.sendEmailVerification()) 
        .then(new Consumer<GdxFirebaseUser>() {
            @Override
            public void accept(GdxFirebaseUser user) {
                success();
            }
        })   
    }

}

```