# Android笔记之Notification
通知是您可以在应用的常规 UI 外部向用户显示的消息。当您告知系统发出通知时，它将先以图标的形式显示在通知区域中。用户可以打开抽屉式通知栏查看通知的详细信息。 通知区域和抽屉式通知栏均是由系统控制的区域，用户可以随时查看。

## Nofitication相关

### 官方文档网址

	官方：http://developer.android.com/design/patterns/notifications.html
	使用教程 ：http://developer.android.com/training/notify-user/index.html 
	开发文档 ：http://developer.android.com/reference/android/app/Notification.html
	
### 主要相关类

NotificationManager ： 是状态栏通知的管理类，负责发通知、清除通知等操作。

Notification为通知信息类，它里面对应了通知栏的各个属性; 
注：使用建造者模式构建 Notification 对象。由于 Notification.Builder 仅支持 Android 4.1及之后的版本，为了解决兼容性问题， Google 在 Android Support v4 中加入了 NotificationCompat.Builder 类。与Notification.Builder()类似，二者没有太大区别。

### 基本使用流程

1. 创建Notificatin的Builder类，并设置相关内容及Features；
2. 定义Notification的Action;
3. 设置Notification的点击事件（PendingIntent）；
4. 调用NotificationManager进行发送通知；

## Notification的基本操作

#### 创建通知

Notification 对象必须包含以下内容：

小图标，由 setSmallIcon() 设置
标题，由 setContentTitle() 设置
详细文本，由 setContentText() 设置

···java
NotificationCompat.Builder builder = new NotificationCompat.Builder(this)
        .setSmallIcon(R.drawable.notification_icon)
        .setContentTitle("My notification")
        .setContentText("Hello World!"); 
···

#### 发送通知

```java
NotificationManager manager = (NotificationManager) mContext.getSystemService(Context.NOTIFICATION_SERVICE);
manager.notify(notifyId, builder.build());
```

#### 更新通知

与发送通知相关，只需要再次发送相同ID的Notification就可以了。

#### 取消通知

```java
NotificationManager manager = (NotificationManager) mContext.getSystemService(Context.NOTIFICATION_SERVICE);

// 取消notifyId关联的通知
manager.cancel(notifyId);

// 清除指定 TAG 和 ID 的通知
manager.cancel(tag, notifyId);

// 清除所有该应用之前发送的通知
manager.cancelAll();
``` 
注： 如果你是通过 NotificationManager.notify(String tag, int id, Notification notify) 方法创建的通知，那么只能通过 NotificationManager.cancel(String tag, int id) 方法才能清除对应的通知，调用NotificationManager.cancel(int id) 无效。

#### 相关属性

```java
builder.setContentTitle("新的短消息")                // 设置通知标题
        .setContentText("晚上的课你还上不上？")      // 设置内容
        .setSmallIcon(R.drawable.ofm_feedback_icon)  // 设置小图标，如果不设置大图标那么，小图标就会变成大图标
        .setLargeIcon(BitmapFactory.decodeResource(getResources(), R.drawable.ic_launcher))    // 设置大图标
        .setNumber(5)                                // 通知的数据 ，即上图中的第5项
        .setSound(Uri.parse("/storage/sdcard0/ttpod/song/bb.mp3"))    //设置声音
        .setVibrate(new long[]{0,400,200,500})       // 设置震动; 延迟0ms，然后振动400ms，再延迟2ms，接着在振动500ms。。。
        .setTicker("你有新的短消息")                 // 通知发送后会先在屏幕最顶的状态栏弹出Ticker和小图标
        .setDefaults(Notification.DEFAULT_ALL)       // 设置默认的声音，闪光灯，震动 ， 就是用系统默认的设置
        .setOngoing(true);                           // 设置是否为常驻通知，如果是则用户手动是无法清除的，必须由程序清除，比如关闭程序时自动清除
        .setAutoCancel(true);                        // 设置为自动清除，如果设置了单击通知事件的话；即单击通知后，通知会自动清除，前提是设置了通知的点击事件
```

#### 状态栏摘要
setTicker() 在 api 21 后不再显示，仅用于辅助服务。

#### 进度条
当使用了 setSubText() 后，进度条将不显示， 但api 24 之后，setSubText() 不再影响进度条
```java
int max = 100; // 进度最大值
int progress = 50;  // 当前进度
int indeterminate = false; // 是否是不明确的进度条
builder.setProgress(max, progress, indeterminate);
```


#### setSmallIcon()与setLargeIcon()区别
当 setSmallIcon() 与 setLargeIcon() 同时存在时, smallIcon 显示在通知的右下角, largeIcon 显示在左侧; 但当只设置 setSmallIcon() 时, smallIcon 显示在左侧; 

#### 设置Notification效果

Notification 有震动、响铃、呼吸灯三种响铃效果，可以通过 setDefaults(int defualts) 方法来设置；
注： 一旦设置了 Default 效果，自定义的效果就会失效。

```
Notification.DEFAULT_VIBRATE    // 添加默认震动提醒  需要权限： android.permission.VIBRATE
Notification.DEFAULT_SOUND      // 添加默认声音提醒；设置此值后，调用setSound()设置自定义声音无效
Notification.DEFAULT_LIGHTS     // 添加默认三色灯提醒；使用时须与 Notification.FLAG_SHOW_LIGHTS 结合使用，否则无效
Notification.DEFAULT_ALL        // 添加默认以上3种全部提醒
```

#### 其它Notification效果

```
Notification.FLAG_ONGOING_EVENT      // 发起正在运行事件（活动中）
Notification.FLAG_INSISTENT          // 让声音、振动无限循环，直到用户响应 （取消或者打开）
Notification.FLAG_ONLY_ALERT_ONCE    // 发起Notification后，铃声和震动均只执行一次
Notification.FLAG_AUTO_CANCEL        // 用户单击通知后自动消失
Notification.FLAG_NO_CLEAR           // 只有调用NotificationManager.cancel()时才会清除
Notification.FLAG_FOREGROUND_SERVICE // 表示正在运行的服务
```

注： NotificationCompat.Builder 未提供设置方法，只能通过 Notification
```java
Notification n = builder.build();
// 持续提醒直到用户响应
n.flags |= Notification.FLAG_INSISTENT;
// 用户无法取消
n.flags |= Notification.FLAG_NO_CLEAR;
manager.notify(notifyId, n);
```
#### 优先级

```
Notification.PRIORITY_MAX      // 重要而紧急的通知，通知用户这个事件是时间上紧迫的或者需要立即处理的。
Notification.PRIORITY_HIGH     // 高优先级用于重要的通信内容，例如短消息或者聊天，这些都是对用户来说比较有兴趣的
Notification.PRIORITY_DEFAULT  // 默认优先级用于没有特殊优先级分类的通知
Notification.PRIORITY_LOW      // 低优先级可以通知用户但又不是很紧急的事件。只显示状态栏图标
Notification.PRIORITY_MIN      // 用于后台消息 (例如天气或者位置信息)。只有用户下拉通知抽屉才能看到内容
```

#### 添加Action
从 api 19 开始支持添加操作按钮，每个展开的Notification可包含最多3个操作按钮

``` java

	// 添加操作按钮
    // builder.addAction(icon1, title1, pendingIntent1);

    Notification downloadingNotification(
            Context context, NotificationInfo info) {
        NotificationCompat.Action cancelAction = new NotificationCompat.Action.Builder(
                android.R.id.closeButton,
                "取消",
                cancelPendingIntent(
                        context, info.getNotificationId()))
                .build();

        NotificationCompat.Builder builder = new NotificationCompat.Builder(context, CHANNEL_ID)
						...
                        .addAction(cancelAction);
        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.N) {
            builder.setSubText(downloadStatus);
        } else {
            builder.setContentInfo(downloadStatus);
        }
        return builder.build();
    }

    private PendingIntent cancelDownloadPendingIntent(Context context, int requestCode) {
        Intent intent = buildActionIntentForService(context, ACTION_CANCEL);
        return PendingIntent.getService(context, requestCode,intent, PendingIntent.FLAG_CANCEL_CURRENT);
    }
	
	private Intent buildActionIntentForService(Context context, String action) {
        ComponentName component = new ComponentName(
                context.getPackageName(), XXNotificationService.class.getName());
        Intent intent = new Intent(action);
        intent.setComponent(component);
        return intent;
    }

```

#### PendingIntent相关

##### 创建PendingIntent
```java
public static PendingIntent getActivity(Context context, int requestCode, Intent intent, int flags); //获取一个用于启动 Activity 的 PendingIntent 对象
public static PendingIntent getService(Context context, int requestCode, Intent intent, int flags);  //获取一个用于启动 Service 的 PendingIntent 对象
public static PendingIntent getBroadcast(Context context, int requestCode, Intent intent, int flags) //获取一个用于向 BroadcastReceiver 广播的 PendingIntent 对象
```

##### PendingIntent 属性flag

FLAG_CANCEL_CURRENT:  如果当前系统中已经存在一个相同的 PendingIntent 对象，那么就将先将已有的 PendingIntent 取消，然后重新生成一个 PendingIntent 对象。
FLAG_NO_CREATE:       如果当前系统中不存在相同的 PendingIntent 对象，系统将不会创建该 PendingIntent 对象而是直接返回 null 。
FLAG_ONE_SHOT:        该 PendingIntent 只作用一次。
FLAG_UPDATE_CURRENT:  如果系统中已存在该 PendingIntent 对象，那么系统将保留该 PendingIntent 对象，但是会使用新的 Intent 来更新之前 PendingIntent 中的 Intent 对象数据，例如更新 Intent 中的 Extras 。

##### 创建返回栈PendingIntent

默认情况下，从通知启动一个Activity，按返回键会回到主屏幕。
但某些时候有按返回键仍然留在当前应用的需求，这就要用到TaskStackBuilder了。

```java 
	Notification.Builder mBuilder = new Notification.Builder(context)
					.setSound(android.provider.Settings.System.DEFAULT_NOTIFICATION_URI)
					.setSmallIcon(R.mipmap.ic_launcher)
					.setContentTitle("广播接受者标题，小杨")
					.setContentText("广播接受者内容，扯犊子")
					.setAutoCancel(true);
	Log.i(TAG, "onReceive: intent" + intent.getClass().getName());
	Intent resultIntent = new Intent(context, MainActivity.class);
	//创建返回栈
	TaskStackBuilder stackBuilder = TaskStackBuilder.create(context);
	//将该Activity添加为栈顶
	stackBuilder.addParentStack(MainActivity.class);
	//添加Intent到栈顶
	stackBuilder.addNextIntent(resultIntent);
	PendingIntent resultPendingIntent = stackBuilder.getPendingIntent(0, PendingIntent.FLAG_UPDATE_CURRENT);
	mBuilder.setContentIntent(resultPendingIntent);
	NotificationManager mNotificationManager = (NotificationManager)
			context.getSystemService(Context.NOTIFICATION_SERVICE);
	mNotificationManager.notify(1, mBuilder.build());

```

#### 浮动通知

Android 5.0(API level 21)开始，当屏幕未上锁且亮屏时，通知可以以小窗口形式显示。用户可以在不离开当前应用前提下操作该通知。

```java
	NotificationCompat.Builder mNotifyBuilder = 
		new NotificationCompat.Builder(this)
			.setContentTitle("New Message")
			.setContentText("You've received new messages.")
			.setSmallIcon(R.drawable.ic_notify_status)
			.setFullScreenIntent(pendingIntent, false);
```

以下两种情况会显示浮动通知:
1. setFullScreenIntent()，如上述示例。
2. 通知拥有高优先级且使用了铃声和振动

#### 锁屏通知
Android 5.0(API level 21)开始，通知可以显示在锁屏上。用户可以通过设置选择是否允许敏感的通知内容显示在安全的锁屏上。
你的应用可以通过setVisibility()控制通知的显示等级:

```
VISIBILITY_PRIVATE   //显示基本信息，如通知的图标，但隐藏通知的全部内容
VISIBILITY_PUBLIC    //显示通知的全部内容
VISIBILITY_SECRET    //不显示任何内容，包括图标
```

#### 自定义Notification

Android系统允许使用RemoteViews来自定义通知。
自定义普通视图通知高度限制为64dp，大视图通知高度限制为256dp。同时，建议自定义通知尽量简单，以提高兼容性。

自定义通知需要做如下操作:
1. 创建自定义通知布局
2. 使用RemoteViews定义通知组件，如图标、文字等
3. 调用setContent()将RemoteViews对象绑定到NotificationCompat.Builder
4. 同正常发送通知流程

##### 定义通知文本样式
通知的背景颜色在不同的设备和版本中有所不同，Android2.3开始，系统定义了一套标准通知文本样式，建议自定义通知使用标准样式，这样有助于通知文本可见。

通知文本样式:
```
Android 5.0之前可用:
android:style/TextAppearance.StatusBar.EventContent.Title    // 通知标题样式  
android:style/TextAppearance.StatusBar.EventContent             // 通知内容样式  

Android 5.0及更高版本:  
android:style/TextAppearance.Material.Notification.Title         // 通知标题样式  
android:style/TextAppearance.Material.Notification                  // 通知内容样式 
```
更多通知的标准样式和布局，可参考源码frameworks/base/core/res/res/layout路径下的通知模版如:
```
//Android 5.0之前:  
notification_template_base.xml  
notification_template_big_base.xml  
notification_template_big_picture.xml  
notification_template_big_text.xml  

//Android 5.0 及更高版本:  
notification_template_material_base.xml  
notification_template_material_big_base.xml  
notification_template_material_big_picture.xml  
notification_template_part_chronometer.xml  
notification_template_progressbar.xml  
```

本文内容基本上都直接参考于下面的文章，因为不需要每次做功能时都到处去查，因此从各大神那里整理一份自己的笔记；

参考文章：

	https://blog.csdn.net/xxdw1992/article/details/81448919
	https://kotlintc.com/articles/5135
	https://www.jianshu.com/p/d2051a785309
	https://my.oschina.net/u/1402227/blog/403283
	https://www.jianshu.com/p/22e27a639787

