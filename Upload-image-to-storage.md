```java
class UploadImageExample {

    @Override
    void action() {
        GdxFIRStorage.instance()
                .upload(STORAGE_PATH, Gdx.files.internal("badlogic.jpg").readBytes())
                .after(GdxFIRAuth.instance().signInAnonymously())
                .then(new Consumer<FileMetadata>() {
                    @Override
                    public void accept(FileMetadata fileMetadata) {
                        success();
                    }
                });
    }

}
```