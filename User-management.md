```java
class CreateUserExample {

    @Override
    void action() {
        GdxFIRAuth.inst().signInWithToken(new String("123")).then(new UserConsumer());
    }

}

class UpdateUserEmailConsumer implements Consumer<GdxFirebaseUser> {

    @Override
    public void accept(GdxFirebaseUser gdxFirebaseUser) {
        // Update an user email
        gdxFirebaseUser.updateEmail("bob@example.com")
        .then(new SendEmailVerificationConsumer());        
    }

}

class SendEmailVerificationConsumer implements Consumer<GdxFirebaseUser> {

    @Override
    public void accept(GdxFirebaseUser user) {
        user.reload()
        .then(user.sendEmailVerification())
        .then(new Consumer<GdxFirebaseUser>() {
            @Override
            public void accept(GdxFirebaseUser gdxFirebaseUser) {
                success();
            }
        })
   }

}

```