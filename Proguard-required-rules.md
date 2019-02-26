Following rules should be added to `android/proguard-project.txt` and `ios-moe/proguard.append.cfg`:

```
-keep class pl.mk5.gdx.fireapp.**{*;}
-keepattributes Signature
-keepattributes *Annotation*

# Keep all POJO objects which you had used as Database models.
-keepclassmembers class com.yourcompany.models.** {*;}
```