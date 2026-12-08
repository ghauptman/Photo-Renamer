# Photo Renamer

Photo Renamer is an offline Android app that gives batches of photos consistent filenames. It exports renamed copies in a ZIP and leaves the original photos untouched.

## Install

1. Download [PhotoRenamer-v1.1.apk](https://chatgpt.com/library?file_id=libfile_c41e351fd5f08191a034a8835488bfd3&account_id=personal).
2. Open the APK from Downloads. If Android prompts you, allow installation from the app you used to open the file, then tap Install or Update.
3. Open Photo Renamer.

Version 1.1 requires Android 6.0 or later. The APK is Android-only.

## Rename and export photos

1. Enter the album location to use as the filename prefix.
2. Tap **Choose photos** or **Browse files** and select your images. The app accepts JPG, PNG, and WebP files up to 20 MB each, with a limit of 100 photos per album.
3. Optionally add people by their initials and tap those initials on each photo to tag it. Reference photos are optional.
4. Review the filenames. Tap the pencil icon to edit an individual name.
5. Tap **Save renamed photos**, choose a folder such as **Downloads**, and tap **Save**.
6. Extract the ZIP in your file manager. It contains the renamed photos and `filename-map.csv`, which lists their original and exported names.

The workspace is temporary. Export your photos before closing the app or starting a new batch.

## Build the earlier Android source

Extract `PhotoRenamerAndroid.zip` and open the project in Android Studio with JDK 17 and Android SDK 35. The project uses Android Gradle Plugin 8.7.3 and Gradle 8.9.

Build a debug APK in Android Studio or run `gradle assembleDebug` from the project root. The output is `app/build/outputs/apk/debug/app-debug.apk`. This earlier source build requires Android 8.0 or later.
