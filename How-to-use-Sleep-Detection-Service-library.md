This page will describe how to use the SleepDetection library.

**First, in the file src/main/AndroidManifest.xml. :**

1. Add  permission: 

    `<uses-permission android:name="android.permission.RECORD_AUDIO" />`

    `<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />`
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

**Second, in the relative Activities initiate the service:**

`this.startService(new Intent(this, SleepService.class));`

**Third, receive the data**

This API will sample the result of the percentage of the sleep probability for every 30 seconds.
To receive the probability. 

Initiate an broadcast receiver with:

1. `Action = "SensorData "`

2. `getString = "probablity"`

To get Raw data:

1. `Action = "SensorData"`

2. `getString = "maxAmplitude"`

3. `getString = "lightIntensity"`
