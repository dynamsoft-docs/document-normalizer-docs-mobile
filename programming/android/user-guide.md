---
layout: default-layout
title: Detect and Normalize Document - Android User Guide
description: This page introduces how to detect and normalize documents with Dynamsoft Capture Vision Android SDK.
keywords: user guide, android, document scanner
needAutoGenerateSidebar: true
needGenerateH4Content: true
noTitleIndex: true
permalink: /programming/android/user-guide.html
---

# Android User Guide for Document Scanner Integration

In this guide, you will learn step by step how to build a document scanner application with Dynamsoft Capture Vision Android SDK.

- [Android User Guide for Document Scanner Integration](#android-user-guide-for-document-scanner-integration)
  - [Requirements](#requirements)
  - [Add the SDK](#add-the-sdk)
  - [Build Your First Application](#build-your-first-application)
    - [Create a New Project](#create-a-new-project)
    - [Include the Library](#include-the-library)
    - [Initialize License](#initialize-license)
    - [MainActivity for Realtime Document Normalization](#mainactivity-for-realtime-document-normalization)
      - [Initialize Camera Module](#initialize-camera-module)
      - [Initialize Capture Vision Router](#initialize-capture-vision-router)
      - [Add a Captured Result Receiver and Filter](#add-a-captured-result-receiver-and-filter)
      - [Start and Stop Video Document Normalization](#start-and-stop-video-document-normalization)
      - [Additional Steps in MainActivity](#additional-steps-in-mainactivity)
    - [ResultActivity for Displaying the Normalized Image](#resultactivity-for-displaying-the-normalized-image)
      - [Display the Normalized Image](#display-the-normalized-image)
    - [Build and Run the Project](#build-and-run-the-project)

## Requirements

- Supported OS: Android 5.0 (API Level 21) or higher.
- Supported ABI: **armeabi-v7a**, **arm64-v8a**, **x86** and **x86_64**.
- Development Environment:
   - IDE: **Android Studio 2024.3.2** suggested.
   - JDK: **Java 17** or higher.
   - Gradle: **8.0** or higher.

## Add the SDK

1. Open the file `[App Project Root Path]\settings.gradle` and add the Maven repository:

   <div class="sample-code-prefix"></div>
   >- groovy
   >- kts
   >
   >1. 
   ```groovy
   dependencyResolutionManagement {
      repositoriesMode.set(RepositoriesMode.FAIL_ON_PROJECT_REPOS)
      repositories {
             google()
             mavenCentral()
             maven {
                url "https://download2.dynamsoft.com/maven/aar"
             }
      }
   }
   ```
   2. 
   ```kotlin
   dependencyResolutionManagement {
      repositoriesMode.set(RepositoriesMode.FAIL_ON_PROJECT_REPOS)
      repositories {
             google()
             mavenCentral()
             maven {
                url = uri("https://download2.dynamsoft.com/maven/aar")
             }
      }
   }
   ```

   > Note: If you are using gradle 6.x or older version, the maven dependencies should be configured in  `[App Project Root Path]\app\build.gradle`

2. Open the file `[App Project Root Path]\app\build.gradle` and add the dependencies:

   <div class="sample-code-prefix"></div>
   >- groovy
   >- kts
   >
   >1. 
   ```groovy
   dependencies {
      implementation 'com.dynamsoft:capturevisionbundle:3.6.6000'
   }
   ```
   2. 
   ```kotlin
   dependencies {
      implementation("com.dynamsoft:capturevisionbundle:3.6.6000")
   }
   ```

3. Click **Sync Now**. After the synchronization is complete, the SDK is added to the project.

## Build Your First Application

In this section, let's see how to create a HelloWorld app for detecting and normalizing documents from camera video input.

>Note:
>
> - Android Studio 2024.1.2 is used here in this guide.
> - You can get the similar source code of the HelloWorld app from the following link
>   - [ScanDocument Android Sample](https://github.com/Dynamsoft/capture-vision-mobile-samples/tree/main/Android/ScanDocument){:target="_blank"}.

### Create a New Project

1. Open Android Studio, select **File > New > New Project**.

2. Choose the correct template for your project. In this sample, we use **Empty Views Activity**.

3. When prompted, choose your app name 'HelloWorld' and set the **Save** location, **Language** (we use Java here), and **Minimum SDK** (we use 21 here).
    > Note:
    >
    > - With **minSdkVersion** set to 21, your app is compatible with more than 94.1% of devices on the Google Play Store (last update: March 2021).

### Include the Library

Add the SDK to your new project. Please read [Add the SDK](#add-the-sdk) section for more details.

### Initialize License

1. Create the file `MyApplication.java`, import the `LicenseManager` class, and initialize the license.

   ```java
   import android.app.Application;
   import android.util.Log;

   import com.dynamsoft.license.LicenseManager;

   public class MyApplication extends Application {
      @Override
      public void onCreate() {
         super.onCreate();
         LicenseManager.initLicense("DLS2eyJvcmdhbml6YXRpb25JRCI6IjIwMDAwMSJ9", (isSuccess, error) -> {
            if (!isSuccess) {
               Log.e("License", "InitLicense Error: " + error);
            }
         });
      }
   }
   ```

2. In the `AndroidManifest.xml` file, set the class as the name of the application.

   ```xml
   <application
      android:name=".MyApplication"
      ...>
   ```

   >Note:  
   >  
   >- The license string here grants a time-limited free trial which requires network connection to work.
   >- You can request a 30-day trial license via the [Request a Trial License](https://www.dynamsoft.com/customer/license/trialLicense?product=ddn&utm_source=guide&package=android){:target="_blank"} link

### MainActivity for Realtime Document Normalization

#### Initialize Camera Module

1. In the Project window, open **app > res > layout > `activity_main.xml`** and create a DCE camera view section under the root node.

    ```xml
    <com.dynamsoft.dce.CameraView
        android:id="@+id/camera_view"
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        app:layout_constraintBottom_toBottomOf="parent"
        app:layout_constraintLeft_toLeftOf="parent"
        app:layout_constraintRight_toRightOf="parent"
        app:layout_constraintTop_toTopOf="parent">
    </com.dynamsoft.dce.CameraView>
    ```

2. Import the camera module, initialize the camera view and bind it to the created Camera Enhancer instance in the file `MainActivity.java`.

   ```java
   ...
   
   import com.dynamsoft.dce.CameraView;
   import com.dynamsoft.dce.CameraEnhancer;
   import com.dynamsoft.dce.utils.PermissionUtil;

   public class MainActivity extends AppCompatActivity {
      private CameraEnhancer mCamera;

      @Override
      protected void onCreate(Bundle savedInstanceState) { 

         ...

         CameraView cameraView = findViewById(R.id.camera_view);
         mCamera = new CameraEnhancer(cameraView, MainActivity.this);
 
         PermissionUtil.requestCameraPermission(MainActivity.this);
      }
   }
   ```

#### Initialize Capture Vision Router

1. Import and initialize the capture vision router, and set the created Camera Enhancer instance as the input image source.

   ```java
   ...

   import com.dynamsoft.cvr.CaptureVisionRouter;
   import com.dynamsoft.cvr.CaptureVisionRouterException;

   public class MainActivity extends AppCompatActivity {
      
      ...

      private CaptureVisionRouter mRouter;

      @Override
      protected void onCreate(Bundle savedInstanceState) { 
         
         ...

         mRouter = new CaptureVisionRouter();
         try {
               mRouter.setInput(mCamera);
         } catch (CaptureVisionRouterException e) {
               e.printStackTrace();
         }
      }
   }
   ```

#### Add a Captured Result Receiver and Filter

1. Add a result receiver to get the deskewed image results. The deskewed image is the normalized image of the document.

   ```java
   ...

   import android.content.Intent;

   import androidx.annotation.NonNull;

   import com.dynamsoft.core.basic_structures.EnumCrossVerificationStatus;
   import com.dynamsoft.core.basic_structures.ImageData;
   import com.dynamsoft.cvr.CapturedResultReceiver;
   import com.dynamsoft.ddn.DeskewedImageResultItem;
   import com.dynamsoft.ddn.ProcessedDocumentResult;

   public class MainActivity extends AppCompatActivity {
      
      ...

      public static ImageData mNormalizedImageData;
      private boolean mJumpToOtherActivity = false;

      @Override
      protected void onCreate(Bundle savedInstanceState) { 
         
         ...
         
         mRouter.addResultReceiver(new CapturedResultReceiver() {
            @Override
            public void onProcessedDocumentResultReceived(@NonNull ProcessedDocumentResult result) {
               if (result.getDeskewedImageResultItems().length > 0) {
                  DeskewedImageResultItem deskewedImageResultItem = result.getDeskewedImageResultItems()[0];
                  if (deskewedImageResultItem.getCrossVerificationStatus() == EnumCrossVerificationStatus.CVS_PASSED || mJumpToOtherActivity)
                  {
                     mRouter.stopCapturing();
                     mJumpToOtherActivity = false;
                     mNormalizedImageData = deskewedImageResultItem.getImageData();

                     Intent intent = new Intent(MainActivity.this, ResultActivity.class);
                     startActivity(intent);
                  }
               }
            }
         });
      }
   }
   ```

2. Add a result cross filter to validate the deskewed image result across multiple frames.

   ```java
   ...
   import com.dynamsoft.core.basic_structures.EnumCapturedResultItemType;
   import com.dynamsoft.utility.MultiFrameResultCrossFilter;

   public class MainActivity extends AppCompatActivity {
      
      ...

      @Override
      protected void onCreate(Bundle savedInstanceState) { 
         
         ...
         MultiFrameResultCrossFilter filter = new MultiFrameResultCrossFilter();
         filter.enableResultCrossVerification(EnumCapturedResultItemType.CRIT_DESKEWED_IMAGE, true);
         mRouter.addResultFilter(filter);
      }
   }
   ```

#### Start and Stop Video Document Normalization

1. Override the `MainActivity.onResume` function to open the camera and start video document normalization, override the `MainActivity.onPause` function to close the camera and stop video document normalization.

   ```java
   ...

   import android.util.Log;

   import com.dynamsoft.core.basic_structures.CompletionListener;
   import com.dynamsoft.cvr.EnumPresetTemplate;

   public class MainActivity extends AppCompatActivity {
      
      ...

      @Override
      public void onResume() {
         super.onResume();
         mCamera.open();
         mRouter.startCapturing(EnumPresetTemplate.PT_DETECT_AND_NORMALIZE_DOCUMENT, new CompletionListener() {
            @Override
            public void onSuccess() {

            }
            @Override
            public void onFailure(int errorCode, String errorString) {
               Log.e("MainActivity", "onFailure: " + errorString);
            }
         });
      }

      @Override
      public void onPause() {
         super.onPause();
         mCamera.close();
         mRouter.stopCapturing();
      }
   }
   ```

2. Add `onCaptureBtnClick` function to confirm the capture. After you start capturing, the SDK will process the video frames from the Camera Enhancer, then send the deskewed image results to the registered result receiver.

   ```java
   ...

   import android.view.View;

   public class MainActivity extends AppCompatActivity {
      
      ...

      public void onCaptureBtnClick(View v) {
         mJumpToOtherActivity = true;
      }
   }
   ```

#### Additional Steps in MainActivity

1. In the Project window, open **app > res > layout > `activity_main.xml`**, create a button under the root node to capture the quads detected on the image.

   ```xml
   ...

   <Button
      android:id="@+id/btn_capture"
      android:layout_width="130dp"
      android:layout_height="50dp"
      android:layout_marginBottom="8dp"
      android:onClick="onCaptureBtnClick"
      android:text="Capture"
      app:layout_constraintBottom_toBottomOf="parent"
      app:layout_constraintEnd_toEndOf="parent"
      app:layout_constraintHorizontal_bias="0.5"
      app:layout_constraintStart_toStartOf="parent" />
   ```

### ResultActivity for Displaying the Normalized Image

#### Display the Normalized Image

1. Create a new **Empty Views Activity** named `ResultActivity`.

2. In the AndroidManifest.xml file, check the declaration of `ResultActivity`. Android Studio adds one when it creates the activity. Edit that element, and do not add a second one.

   ```xml

   ...

        <activity
            android:name=".MainActivity"
            android:exported="true">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />

                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>
        <activity android:name=".ResultActivity"
            android:label="Result Activity">
        </activity>
   
   ...

   ```

3. In the Project window, open **app > res > layout > `activity_result.xml`**, create an image view under the root node to display the result image.

   ```xml
   <ImageView
      android:id="@+id/iv_normalize"
      android:layout_width="match_parent"
      android:layout_height="match_parent"/>
   ```

4. In the file `ResultActivity.java`, display the normalized image.

   ```java
   import android.os.Bundle;
   import android.widget.ImageView;

   import androidx.annotation.Nullable;
   import androidx.appcompat.app.AppCompatActivity;
   import com.dynamsoft.core.basic_structures.CoreException;

   public class ResultActivity extends AppCompatActivity {

      @Override
      protected void onCreate(@Nullable Bundle savedInstanceState) {
         super.onCreate(savedInstanceState);
         setContentView(R.layout.activity_result);

         ImageView ivNormalize = findViewById(R.id.iv_normalize);

         try {
            ivNormalize.setImageBitmap(MainActivity.mNormalizedImageData.toBitmap());
         } catch (CoreException e) {
            e.printStackTrace();
         }
      }
   }
   ```

### Build and Run the Project

1. Select the device that you want to run your app on from the target device drop-down menu in the toolbar.

2. Click the **Run app** button, then Android Studio installs your app on your connected device and starts it.

You can download the similar source code here:

- [ScanDocument Android Sample](https://github.com/Dynamsoft/capture-vision-mobile-samples/tree/main/Android/ScanDocument){:target="_blank"}.
