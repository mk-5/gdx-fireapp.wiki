
The filtering may be done by the following methods:

- GdxFIRDatabase#orderBy
- GdxFIRDatabase#filter



### Order by

You have the following order-by modes to work with:

- OrderByMode.**ORDER_BY_CHILD**
- OrderByMode.**ORDER_BY_KEY**
- OrderByMode.**ORDER_BY_VALUE**



These modes are equivalents of firebase order by methods. The second argument of the **orderBy method** is optional so it can be null. It is useful only for **ORDER_BY_CHILD** mode for specifying the child name.



### Filtering

You have following filter types to work with:

- FilterType.**LIMIT_FIRST**
- FilterType.**LIMIT_LAST**
- FilterType.**START_AT**
- FilterType.**END_AT**
- FilterType.**EQUAL_TO**



These types are equivalents of firebase limiting/filtering methods. In contrast to the order-by, you can combine multiple filters with one query. The types: **START_AT**, **END_AT**, and **EQUAL_TO** are dependent on current order-by mode. You can read more about it in firebase SDK docs or take a look at the following examples.



#### Limitation

- A filter method second argument should be one of the following types: **String**, **Double**, **Boolean** otherwise the API throws an exception.
- You can use filtering API only when you try to fetch List or Map otherwise the API throws an exception.
- Remember that you have to use only one order by clause for one query.




### Examples

Limiting items

````java
GdxFIRDatabase.inst().inReference("/items")
    .filter(FilterType.LIMIT_FIRST, 2)
    .readValue(List.class)
    .then(new Consumer...);
````



Get docs which have key between 2 and 3

````java
GdxFIRDatabase.inst().inReference("/items")
    .orderBy(OrderByMode.ORDER_BY_KEY, null)
    .filter(FilterType.START_AT, "2")
    .filter(FilterType.END_AT, "3")
    .readValue(List.class)
    .then(new Consumer...);
````



Ordering by POJO field

````java
GdxFIRDatabase.inst().inReference("/items")
    .orderBy(OrderByMode.ORDER_BY_CHILD, "some_field")
    .onDataChange(List.class)
    .then(new Consumer...);
````



Get the items for the given field.

````java
GdxFIRDatabase.inst().inReference("/employee")
    .filter(FilterType.EQUAL_TO, "5000")
    .orderBy(OrderByMode.ORDER_BY_CHILD, "salary")
    .readValue(List.class)
    .then(new Consumer<List<Employee>>() {
        @Override
        @MapConversion(Employee.class)
        public void accept(List<Employee> list) {
            for (Employee e : list) {
                // Do something
            }
    });
````