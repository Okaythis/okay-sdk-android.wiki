[Demo app](https://github.com/Okaythis/okay-android-sdk-usage-example)

## Connect SDK to Your Project


In your app module **build.gradle** add this: 
```groovy
repositories {
    maven {
        url 'https://dl.bintray.com/okaythis/maven'
    }
}
dependencies {
    implementation 'com.okaythis.sdk:psa:1.0.7'
}
```
Also add this to your app module **build.gradle**:
```kotlin
android {
    buildTypes {
        release {
            minifyEnabled false
            proguardFiles getDefaultProguardFile('proguard-android-optimize.txt'), 'proguard-rules.pro'
        }
    }
    dataBinding {
        enabled = true
    }
    compileOptions {
        sourceCompatibility = '1.8'
        targetCompatibility = '1.8'
    }
}
```

## Init PSA SDK
In your **Application** class in onCreate() call:
```java
   PsaManager psaManager = PsaManager.init(this, T extends ExceptionLogger);
   psaManager.setPssAddress(PSS_SERVER endpoint);
```
You can implement your **ExceptionLogger** and PSA will use it for logging exceptions.
Example:
```java
public class MyApplication extends Application {

    @Override
    public void onCreate() {
        super.onCreate();
        PsaManager psaManager = PsaManager.init(this, new CrashlyticsExceptionLogger());
        psaManager.setPssAddress("http://protdemo.demohoster.com");
    }
}
```
Example of the ExceptionLogger implementation, that`s use Crashlytics.
```java
public class CrashlyticsExceptionLogger implements ExceptionLogger {

    @Override
    public void exception(String message, Exception exception) {
        if (!TextUtils.isEmpty(message)) {
            Crashlytics.log(message);
        }

        Crashlytics.logException(exception);
    }

    @Override
    public void setUserIdentificator(String identificator) {
        Crashlytics.setUserIdentifier(identificator);
    }
}
```

## Permissions Request
At first your should request the required permissions from the System.

You can receive a collection of the required permissions by calling:
```java
PsaManager.getRequiredPermissions()
```
## Push Notification
In your app, you should configre the receiver for the [Firebase Cloud Messages](https://firebase.google.com/docs/cloud-messaging/android/client).

You should save Firebase **instanceId** for later usage - that will be your **appPNS**.

PSS will send push notifications to your app when User authorization scenario would be launched. PSS must be properly configured to send push notifications.

## Enroll procedure
After successfully being granted permissions, you should invoke the enroll procedure by:

```java
PsaManager.startEnrollmentActivity(activity Activity, data SpaEnrollData);
```
**activity** - Your activity that will receive enrollment result **onActivityResult**.

**SpaEnrollData** contains:
*  String appPns - Firebase instanceId
*  String pubPss - Should be the same on both app and server.
*  String installationId - Should be the same on both app and server.
*  PageTheme _pageTheme_ - Can be used for the Authorization UI customization [Documentation](https://github.com/Okaythis/protectoria_sdk/wiki/PSATheme) (pass null if you don't need UI customization)
*  PsaType psaType - Use PsaType.OKAY

**pubPss** and **installationId** - You can take [there](https://github.com/Okaythis/okay-example/wiki/Mobile-Client-Settings)

And after successful enrollment - save enrollment result data. Use PsaIntentUtils.enrollResultFromIntent to extract enrollment result from Intent.
For example: 

```java
if (requestCode == PsaConstants.ACTIVITY_REQUEST_CODE_PSA_ENROLL
                && resultCode == Activity.RESULT_OK) {
       PsaEnrollResultData responseData = PsaIntentUtils.enrollResultFromIntent(data);
    // Now save **externalID** and **enrollmentID** for future usage
       yourPreferencesStorage.putEnrollmentId(data.getEnrollmentId());
       yourPreferencesStorage.putExternalId(data.getExternalId());
    // you can navigate user to your app
} else {
    // show error and/or try enroll again
}
```


## Push Notification Parsing
From **FCM** you can receive push notification as a **RemoteMessage** object. 

From this **remoteMessage** you can extract **notificationData**:
```java
Map<String, String> notificationData = remoteMessage.getData();
String type = notificationData.get("type");
String data = notificationData.get("data");
```
If "type" equals 10 then it is a "WakeUpNotification" and it's data JSON containing two fields:
```java
Long tenantId;
Long sessionId;
```

## Authorization

Now you can start authorization request to the SDK by two ways:

1. With activity
```java
PsaManager.startAuthorizationActivity(Activity activity, SpaAuthorizationData authorizationData)
```
In which you will receive:
```java
activity.onActivityResult()
```
for example:
```java
if (requestCode == PsaConstants.ACTIVITY_REQUEST_CODE_PSA_AUTHORIZATION) {
    if (resultCode == Activity.RESULT_OK
                || resultCode == AuthorizationActivity.RESULT_OK_CONSUMED_PUSH) {
        // Show Success message to User
    } else {
        PsaErrorData psaErrorData = PsaIntentUtils.psaErrorDataFromIntent(intent);
        String psaErrorMessage = TextUtils.isEmpty(psaError.getMessage())
                ? psaError.getStatus().toString()
                : psaError.getMessage();
        // Show psaErrorMessage to User.
    }
}

```
or by **LocalBroadcastReceiver** with:
```java
intent filter action = PsaConstants.ACTION_AUTHORIZATION_RESULT_EVENT
```

2. With context
```java
PsaManager.startAuthorizationActivity(Context context, SpaAuthorizationData authorizationData)
```
In which you will receive results only from **LocalBroadcastReceiver**.

### SpaAuthorizationData:
When you create **SpaAuthorizationData** you should provide:
* Long _sessionId_ - From the push notification.
* String _appPNS_ - Firebase instanceID
* PageTheme _pageTheme_ - Can be used for the Authorization UI customization [Documentation](https://github.com/Okaythis/okay-sdk-android/wiki/PageTheme-(Android)) (pass null if you don't need UI customization)
* PsaType _psaType_ - Use **PsaType.OKAY**