```java
class TransactionExample {

    @Override
    void action() {
        GdxFIRDatabase.inst()
                .inReference(reference).setValue(value)
                .then(
                    GdxFIRDatabase.inst().inReference(reference)
                    .transaction(Long.class, new Function<Long, Long>() {
                        @Override
                        public Long apply(Long i) {
                            return i + 1;
                        }
                    })
                )
    }

}
```