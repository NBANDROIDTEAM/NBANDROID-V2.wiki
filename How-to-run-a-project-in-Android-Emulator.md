# How to run a project in Android Emulator
<br><br><br>
![](https://user-images.githubusercontent.com/22594510/56846697-6ea15b00-68d2-11e9-8d84-11f2765dfdbe.png)
<br>
<br>
![](https://user-images.githubusercontent.com/22594510/56846707-88db3900-68d2-11e9-9be3-a1cd54a09f36.png)
<br>
<br>
![](https://user-images.githubusercontent.com/22594510/56846715-a14b5380-68d2-11e9-8541-8f959f86502f.png)
<br>
<br>
![](https://user-images.githubusercontent.com/22594510/56846731-f7b89200-68d2-11e9-9157-7c9244a8b068.png)
<br>
Then wait for the image download. And we can continue..
<br>
![](https://user-images.githubusercontent.com/22594510/56846830-369b1780-68d4-11e9-849f-b181e01c280f.png)
<br>
Setting is not fully completed
<br>
![](https://user-images.githubusercontent.com/22594510/56846845-5599a980-68d4-11e9-9075-281df7310101.png)
<br>
Installation of AVD device is now complete:
<br>
![](https://user-images.githubusercontent.com/22594510/56847052-baee9a00-68d6-11e9-926b-fd7305475483.png)
<br>
If the installed AVD image is not rooted, you need to edit your Android manifest.
<br>
The first option is to define the Main Activity. Add to requested Activity these lines:
<br>
```xml
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />
                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
```
<br>
The second option is to select activity before Run. You need to add a parameter to the desired activity:
<br>

```xml
  <activity
   android:exported="true"></activity>
```

<br>

![](https://user-images.githubusercontent.com/22594510/56847156-d908ca00-68d7-11e9-8f7f-5134e29d4f32.png)

<br>
<br>

![](https://user-images.githubusercontent.com/22594510/56847115-6697ea00-68d7-11e9-8cc2-c2d62ceb4d48.png)

<br>
<br>

![](https://user-images.githubusercontent.com/22594510/56847144-b70f4780-68d7-11e9-878d-cc4234a3e63e.png)