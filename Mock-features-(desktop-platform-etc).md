You can handle unsupported platforms by the mock method. Please look at following example:

```java
GdxFIRApp.instance().setMockObject(new AppDistribution() {
  @Override
  public void configure()
  {
  }
});
```
All of GdxFIR classes implements following method.