# Database POJO Conversion

Firebase database keeps data structured as JSON, so values are covered by following Java types:
- String
- Long
- Double
- Boolean
- Map<String, Object>
- List<Object>

so every POJO in fact are stored in database structure as Map.

When you want to retrieve POJO from database the API can do conversion from Map to POJO for you. To do that you need to specify what type do you expect. You can do it by **@MapConversion** annotation. Please take a look to the following example:

````java
GdxFIRDatabase.instance().inReference("users")
.readValue(List.class, new DataCallback<List<User>>(){
  
  @MapConversion(User.class)
  @Override
  public void onData(List<User> list)
  {
    // Do something with list..
  }
  
  @Override
  public void onError(Exception e)
  {
    // Handle failure
  }
});
````

If @MapConversion is using with List, API go through all retrieved list objects and if the value is instance of Map will be converted, otherwise will be droped from the list and api will log appropiate info.

@MapConversion should be used also for GdxFIRDatabase#onDataChange and GdxFIRDatabase#transactional callbacks.

### Customization

You can provide own map conversion flow by setting the MapConverter instance to GdxFIRDatabase, lets take a look:

````java
GdxFIRDatabase.instance().setMapConverter(new FirebaseMapConverter() {

  @Override
  public <T> T convert(Map<String, Object> map, Class<T> wantedType)
  {
    return null;
  }

  // Should be inversion of convert, for now needed only by GWT platform.
  @Override
  public Map<String, Object> unConvert(Object object)
  {
    return null;
  }

});
````