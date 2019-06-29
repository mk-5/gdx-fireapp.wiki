```java
class AnalyticsExample {

    @Override
    void action() {
        // Remember about GdxFIRApp.inst().configure();

        GdxFIRAnalytics.inst().setScreen("Screen", E2ETestRunner.class);
        GdxFIRAnalytics.inst().logEvent("test", Collections.singletonMap("param1", "value1"));
        GdxFIRAnalytics.inst().setUserId(UUID.randomUUID().toString());
        GdxFIRAnalytics.inst().setUserProperty("user_prop", "test");
        success();
    }

}
```