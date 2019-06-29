class UploadBytesExample {

    private TextureRegion img;

    @Override
    void action() {
        GdxFIRStorage.instance()
                .upload(FILE_PATH, FILE.getBytes())
                .after(GdxFIRAuth.instance().signInAnonymously())
                .then(new Consumer<FileMetadata>() {
                    @Override
                    public void accept(FileMetadata fileMetadata) {
                        success();
                    }
                });
    }

}