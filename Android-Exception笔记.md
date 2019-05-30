## 1. FileUriExposedException
&emsp;&emsp;当应用尝试把文件file:// 形式的Uri暴露给另一个应用进行使用时将会抛出该异常；

详细log如下：
```
2019-05-30 10:33:48.807 7304-7304/com.android.app.yufen W/System.err: android.os.FileUriExposedException: file:///storage/emulated/0/Report/log.zip exposed beyond app through ClipData.Item.getUri()
2019-05-30 10:33:48.808 7304-7304/com.android.app.yufen W/System.err:     at android.os.StrictMode.onFileUriExposed(StrictMode.java:1958)
2019-05-30 10:33:48.808 7304-7304/com.android.app.yufen W/System.err:     at android.net.Uri.checkFileUriExposed(Uri.java:2356)
2019-05-30 10:33:48.808 7304-7304/com.android.app.yufen W/System.err:     at android.content.ClipData.prepareToLeaveProcess(ClipData.java:944)
2019-05-30 10:33:48.808 7304-7304/com.android.app.yufen W/System.err:     at android.content.Intent.prepareToLeaveProcess(Intent.java:10480)
2019-05-30 10:33:48.808 7304-7304/com.android.app.yufen W/System.err:     at android.content.Intent.prepareToLeaveProcess(Intent.java:10486)
2019-05-30 10:33:48.808 7304-7304/com.android.app.yufen W/System.err:     at android.content.Intent.prepareToLeaveProcess(Intent.java:10465)
2019-05-30 10:33:48.808 7304-7304/com.android.app.yufen W/System.err:     at android.app.Instrumentation.execStartActivity(Instrumentation.java:1616)
2019-05-30 10:33:48.808 7304-7304/com.android.app.yufen W/System.err:     at android.app.Activity.startActivityForResult(Activity.java:4564)
2019-05-30 10:33:48.808 7304-7304/com.android.app.yufen W/System.err:     at android.support.v4.app.BaseFragmentActivityApi16.startActivityForResult(BaseFragmentActivityApi16.java:54)
2019-05-30 10:33:48.808 7304-7304/com.android.app.yufen W/System.err:     at android.support.v4.app.FragmentActivity.startActivityForResult(FragmentActivity.java:67)

```

##### 根本原因
&emsp&emsp;在Android 7.0(N)及以上版本，当应用使用file:// 形式的Uri暴露给另一个应用使用时将会抛出该异常。而低于N之前的版本仍然可以使用file://的形式来共享Uri；

&emsp&emsp;在Android6.0(M)，开始引入运行时权限，如果接收file://Uri的app没有申请READ_EXTERNAL_STORAGE权限，在读取文件时会引发崩溃。

##### 解决方案
&emsp;&emsp;使用FileProvider来进行共享；

&emsp;&emsp;FileProvider 是ContentProvider的一个子类，它通过创建content:// 形式的Uri和其他应用之间进行文件安全共享。 Content URI通过使用临时访问权限允许你可以授予读写权限给其它应用,通过Intent.addFlags()添加权限。 

##### 声明FileProvider
&emsp;&emsp;在AndroidManifest.xml中添加声明：
```xml
<manifest>
    ...
    <application>
        ...
		<!--
        android:name是FileProvider组件的完整类名。 
        android:authorities是域名，为了保证唯一性，通常是你的应用包名+fileprovider。 
        android:exported 设置false，因为你不需要暴露它。 
        android:grantUriPermissions设置true,表示允许你可以对文件授予临时权限。
        -->
        <provider
            android:name="android.support.v4.content.FileProvider"
            android:authorities="com.android.app.yufen.fileprovider"
            android:exported="false"
            android:grantUriPermissions="true">
            <meta-data
                android:name="android.support.FILE_PROVIDER_PATHS"
                android:resource="@xml/provider_paths" />
        </provider>
        ...
    </application>
</manifest>
```

##### 定义对外暴露的文件夹路径
&emsp;&emsp;上面声明FileProvider, 在<meta-data的标签中，进行声明对外暴露的文件夹路径的文件是provider_paths.xml(名字随便起); 那么我们需要在该文件中定义对外暴露的文件夹；
```xml
<?xml version="1.0" encoding="utf-8"?>
<paths xmlns:android="http://schemas.android.com/apk/res/android">
    <external-path name="sdcard" path="/"/>
    <external-path name="my_camera" path="/Camera" />
    <external-path name="download" path="/Download"/>
    <root-path name="root" path="/" />
</paths>
```
&emsp;&emsp;<paths>元素可包含下面一个或多个：
```xml
	<!--物理路径相当于Context.getFilesDir() + /path/-->
   <files-path name="name" path="path" />
   
   <!--物理路径相当于Context.getCacheDir() + /path/-->
   <cache-path name="name" path="path" />
   
   <!--物理路径相当于Environment.getExternalStorageDirectory() + /path/-->
   <external-path name="name" path="path" />
   
   <!--物理路径相当于Context.getExternalFilesDir(String)+ /path/-->
   <external-files-path name="name" path="path" />
   
   <!--物理路径相当于Context.getExternalCacheDir() + /path/-->
   <external-cache-path name="name" path="path" />
   
   <!--使用外置SD卡,物理路径相当于/path/ -->
   <root-path name="name" path="path" />

```

##### 获取其它应用能使用的uri

```java
Uri uri;
if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.N) {
    File logFile = new File(mLogFileHiddenPath + mLogFile);
	//
    uri = FileProvider.getUriForFile(mContext, "com.android.app.yufen.fileprovider", logFile);
	//给目标应用一个临时授权
    intent.addFlags(Intent.FLAG_GRANT_READ_URI_PERMISSION);
} else {
    uri = Uri.parse("file://" + mLogFileHiddenPath + mLogFile);
}
intent.putExtra(Intent.EXTRA_STREAM, uri);
```
&emsp;&emsp;在声明FileProvider，android:grantUriPermissions设置true,表示允许你可以对文件授予临时权限；FLAG_GRANT_READ_URI_PERMISSION：表示读取权限; FLAG_GRANT_WRITE_URI_PERMISSION：表示写入权限; 

