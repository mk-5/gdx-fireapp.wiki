Firebase database keeps data structured as JSON, so values are covered by following Java types:
- String
- Long
- Double
- Boolean
- Map<String, Object>
- List<Object>

so every POJO are stored in database structure as Map.

When you want to retrieve POJO from the database, the API can do the conversion from Map to POJO for you. To do that you need to specify what type do you expect. You can do it by **@MapConversion** annotation.   

Lets go to the examples:

````java
GdxFIRDatabase.inst().inReference("users")
.readValue(List.class)
.then(new Consumer<List>() {
    @Override
    public void accept(List list) {
        for(Object o : list){
            // Each 'o' is instance of **Map** here
        }
    }
});
````

````java
GdxFIRDatabase.inst().inReference("users")
.readValue(List.class)
.then(new Consumer<List<User>>() {
    @Override
    @MapConversion(User.class)
    public void accept(List<User> list) {
        for(User u : list){
           // API has converted each map to the a User instance
        }
    }
});
````

**@MapConversion** should be used only with the _List.class_  as a `wanted data type`. API goes through all retrieved list objects, and if the value is an instance of Map API converts it to the type specified inside **@MapConversion** as an argument - otherwise, API drops the object from the list and API logs appropriate information.  

### Customization

You can provide own map conversion flow by setting the MapConverter instance to GdxFIRDatabase, lets take a look:

````java
GdxFIRDatabase.inst().setMapConverter(new FirebaseMapConverter() {

  @Override
  public <T> T convert(Map<String, Object> map, Class<T> wantedType)
  {
    return null;
  }

  // Inversion of convert (needed only by GWT platform)
  @Override
  public Map<String, Object> unConvert(Object object)
  {
    return null;
  }

});
````