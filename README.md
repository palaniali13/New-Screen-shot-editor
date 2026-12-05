# Screenshot Studio Pro — Advanced Source

This is an improved source package based on the supplied ScreenshotEditorPro project.

## Included editor tools
- OCR text detection and replacement (bundled Devanagari model)
- One-tap text removal and OCR re-scan
- Draw tools: pen, marker, arrow, box, circle, censor bar, numbered badge and eyedropper
- Privacy tools: pixelate, blur and magic erase
- Add text and watermark controls
- Image adjustments, filters, crop and frame tools
- Undo / redo, original-image comparison and PNG/JPG/WEBP export

## Improvements in this package
1. **Android 7/8 image loading compatibility:** API 24–27 now use `BitmapFactory`; API 28+ continues using `ImageDecoder`.
2. **Reliable export result:** the save routine now checks whether compression actually succeeded and removes an incomplete MediaStore item on failure.
3. **OCR resource cleanup:** the ML Kit recognizer is closed after success or failure.
4. **Offline/privacy defaults:** removed the unused INTERNET permission and disabled Android backup for app data.
5. **Updated app identity/version:** Screenshot Studio Pro, version 1.1.

## Open and build on Android Studio
1. Extract this ZIP.
2. In Android Studio choose **Open** and select the extracted `ScreenshotEditorPro-main` folder (the folder containing `settings.gradle.kts`).
3. Allow Gradle sync to finish. Use JDK 17.
4. Connect an Android phone with USB debugging enabled, or create an emulator.
5. Press **Run**.

### Important build note
The supplied project did not contain `gradle/wrapper/gradle-wrapper.jar`. Open the project in Android Studio and let it use/download the configured Gradle 8.2 distribution. If Android Studio asks to upgrade Gradle or Android Gradle Plugin, do not upgrade them for the first build; use the versions already specified in the project.

## Compatibility
- Minimum Android: 7.0 (API 24)
- Compile SDK: 34
- Target SDK: 34
- Java/Kotlin target: 17

## Notes
- OCR uses the bundled Devanagari recognizer. It works offline after installation, but the source currently does not include a separate Latin/English OCR model.
- The ZIP contains the Android Studio source project, not a prebuilt APK.
- No automated Android build or device test has been run in this environment. Please build once in Android Studio before installing on your primary phone.
