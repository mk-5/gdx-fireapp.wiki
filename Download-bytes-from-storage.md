```java
class DownloadBytesExample {

    @Override
    void action() {
        GdxFIRStorage.instance()
                .download(FILE_PATH, Long.MAX_VALUE)
                .after(GdxFIRAuth.instance().signInAnonymously())
                .then(new Consumer<byte[]>() {
                    @Override
                    public void accept(byte[] bytes) {
                        success();
                    }
                });
    }

}
```