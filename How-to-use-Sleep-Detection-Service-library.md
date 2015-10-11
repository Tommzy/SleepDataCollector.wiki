This page will describe how to use the SleepDetection library.

**First, in the file src/main/AndroidManifest.xml. :**

1. Add  permission: 

`<?xml version="1.0" encoding="utf-8"?>`
`<manifest xmlns:android="http://schemas.android.com/apk/res/android"`
    `package="com.sleepdatacollector.tommzy.sleepdatacollector" >`

    `<uses-permission android:name="android.permission.INTERNET" />`
    `<uses-permission android:name="android.permission.RECORD_AUDIO" />`
    `<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />`
    `<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />`
    `<application>...</application>`

`</manifest>`
2. Under <application> add: 

        <service
            android:name=".services.SleepService"
            android:enabled="true"
            android:exported="true" >
        </service>
        <service
            android:name=".services.SleepDetectService"
            android:enabled="true"
            android:exported="true" >
        </service>

        <receiver android:name=".PowerConnectionReceiver">
            <intent-filter>
                <action android:name="android.intent.action.ACTION_POWER_CONNECTED"/>
                <action android:name="android.intent.action.ACTION_POWER_DISCONNECTED"/>
            </intent-filter>
        </receiver>

=============================================
**The whole AndroidManifest.xml Example as below**
`<?xml version="1.0" encoding="utf-8"?>`
`<manifest xmlns:android="http://schemas.android.com/apk/res/android"`
    `package="com.sleepdatacollector.tommzy.sleepdatacollector" >`

    `<uses-permission android:name="android.permission.INTERNET" />`
    `<uses-permission android:name="android.permission.RECORD_AUDIO" />`
    `<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />`
    `<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />`

    `<application`
        `android:allowBackup="true"`
        `android:icon="@mipmap/ic_launcher"`
        `android:label="@string/app_name"`
        `android:theme="@style/AppTheme" >`
        `<activity`
            `android:name=".main"`
            `android:label="@string/app_name" >`
            `<intent-filter>`
                `<action android:name="android.intent.action.MAIN" />`

                `<category android:name="android.intent.category.LAUNCHER" />`
            `</intent-filter>`
        `</activity>`
        `<service`
            `android:name=".services.SleepService"`
            `android:enabled="true"`
            `android:exported="true" >`
        `</service>`
        `<service`
            `android:name=".services.SleepDetectService"`
            `android:enabled="true"`
            `android:exported="true" >`
        `</service>`

        `<receiver android:name=".PowerConnectionReceiver">`
            `<intent-filter>`
                `<action android:name="android.intent.action.ACTION_POWER_CONNECTED"/>`
                `<action android:name="android.intent.action.ACTION_POWER_DISCONNECTED"/>`
            `</intent-filter>`
        `</receiver>`

    `</application>`

`</manifest>`

**Second, in the relative Activities initiate the service:**

`this.startService(new Intent(this, SleepService.class));`
The example code below shows main Activity start SleepService and SleepDetectionService
`public class main extends ActionBarActivity {`

    `@Override`
    `protected void onCreate(Bundle savedInstanceState) {`
        `super.onCreate(savedInstanceState);`
        `setContentView(R.layout.activity_main);`
        `startSleepService();`
    `}`

    `public void startSleepService(){`
        `if (!isServiceRunning(this, SleepService.class)) {`
            `this.startService(new Intent(this, SleepService.class));`
            `this.startService(new Intent(this,SleepDetectService.class));`
        `}`
    `}`
`}`


**Third, receive the data**

This API will sample the result of the percentage of the sleep probability for every 30 seconds.
To receive the probability. `


`private final BroadcastReceiver recieveFromSleepService = new BroadcastReceiver() {`
        `@Override`
        `public void onReceive(Context context, Intent intent) {`
            `String action = intent.getAction();`
            `String durationData;`
            `String probData;`
            `int sleepDuration;`
            `int probability;`

            `//take the raw data and save it locally`
            `if (action.equals("SleepData")) {`
                `Bundle extras = intent.getExtras();`
                `try {`
                    `durationData= extras.getString("Duration");`
                    `probData= extras.getString("Probability");`
                    `sleepDuration= Integer.parseInt("durationData");`
                    `probability= Integer.parseInt("probData");`
                `} catch (Exception e) {`
                    `e.printStackTrace();`
                `}`
            `}`
        `}`
    `};`