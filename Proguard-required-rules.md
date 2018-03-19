Following rules should be added to `android/proguard-project.txt` and `ios-moe/proguard.append.cfg` files:

```
-keep class mk.gdx.firebase.**{*;}
-keepattributes Signature
-keepattributes *Annotation*
# Keep all POJO objects which you had used as Database models.
-keepclassmembers class com.yourcompany.models.** {*;}
```