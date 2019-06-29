```java
class ReadValueExample {

    @Override
    void action() {
        GdxFIRDatabase.inst()
            .inReference("/test-value")
            .readValue(String.class)
            .then(new Consumer<String>() {
                @Override
                public void accept(String s) {

                }
            });
    }

}
```