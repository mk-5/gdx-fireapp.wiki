```java
class DatabaseLimitEqualExample {

    @Override
    void action() {
        GdxFIRDatabase.inst().inReference("/employee")
            .filter(FilterType.EQUAL_TO, "5000")
            .orderBy(OrderByMode.ORDER_BY_CHILD, "salary")
            .readValue(List.class)
            .then(new Consumer<List>() {
            
                @Override
                public void accept(List list) {
                    Map<String, String> employeeInfo = (Map<String, String>) list.get(0);
                }

            });
    }

}
```