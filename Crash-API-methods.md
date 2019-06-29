```java
class CrashExample {

    @Override
    void action() {
        GdxFIRCrash.inst().initialize();
        GdxFIRCrash.inst().log("some message");
        success();
    }

}
```