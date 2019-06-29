```java
class ChildEventExample {

    @Override
    void action() {
        // Added
        GdxFIRDatabase.promise()
                .then(GdxFIRDatabase.inst().inReference("/employees").onChildChange(List.class, ChildEventType.ADDED))
                .then(new Consumer<List>() {
                    @Override
                    public void accept(List list) {
                        Gdx.app.log("ChildEventTest", "added");
                    }
                });
        // Changed
        GdxFIRDatabase.promise()
                .then(GdxFIRDatabase.inst().inReference("/employees").onChildChange(List.class, ChildEventType.CHANGED))
                .then(new Consumer<List>() {
                    @Override
                    public void accept(List list) {
                        Gdx.app.log("ChildEventTest", "changed");
                    }
                });
        // Removed
        GdxFIRDatabase.promise()
                .then(GdxFIRDatabase.inst().inReference("/employees").onChildChange(List.class, ChildEventType.REMOVED))
                .then(new Consumer<List>() {
                    @Override
                    public void accept(List list) {
                        Gdx.app.log("ChildEventTest", "removed");
                    }
                });
    }

}
```