```java
class DownloadImageExample {

    private TextureRegion img;

    @Override
    void action() {
        GdxFIRStorage.instance()
                .downloadImage(StorageUploadImageTest.STORAGE_PATH)
                .after(GdxFIRAuth.instance().signInAnonymously())
                .then(new Consumer<TextureRegion>() {
                    @Override
                    public void accept(TextureRegion textureRegion) {
                        img = textureRegion.getTexture();
                    }
                });
    }

}
```