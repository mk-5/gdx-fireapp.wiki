```java
class ReadObjectExample {

    @Override
    void action() {
        GdxFIRDatabase.inst()
            .inReference("/employee-fred")
            .readValue(Employee.class)
            .then(new Consumer<Employee>() {
                @Override
                public void accept(Employee s) {

                }
            });
    }

}
```