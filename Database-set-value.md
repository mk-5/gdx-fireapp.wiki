```java
class SetValueExample {

    @Override
    void action() {
        GdxFIRAuth.inst().signInAnonymously()
            .then(
                 GdxFIRDatabase.inst()
                .inReference("/bob-and-john-max-salary")
                .setValue(10000L)
             )
            .then(
                  GdxFIRDatabase.inst()
                 .inReference("/bob-and-john").push()
                 .setValue(bob)
             )
             .then(
                  GdxFIRDatabase.inst()
                  .inReference("/bob-and-john").push()
                  .setValue(john)
             )
    }

}
```