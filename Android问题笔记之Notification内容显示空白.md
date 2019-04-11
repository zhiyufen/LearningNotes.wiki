### 功能简略描述
我们使用前台Notification来告知用户安装APK的操作过程 ；
### 问题描述：
频率： Sometime

现象：Notification只显示了标题和图标，没有显示内容。

### 原因分析：

1. 查看代码，当前的发Notification的如下：

  a. 在调用startForeground()方法时， 先发一个没内容的Notification；
  ```java
   Notification notification = new NotificationCompat.Builder(context, OtherNotificationChannel.CHANNEL_ID)
                .setColor(context.getResources().getColor(R.color.color_primary))
                .setGroup(Constants.NOTIFICATION_GROUP)
                .setLocalOnly(true)
                .setOngoing(true)
                .setOnlyAlertOnce(true)
                .setPriority(Notification.PRIORITY_DEFAULT)
                .setSmallIcon(Constants.APK_DOWNLOAD_NOTIFICATION_ICON)
                .setVisibility(Notification.VISIBILITY_PUBLIC)
                .setAutoCancel(true)
                .setOngoing(false)
                .setPriority(Notification.PRIORITY_MIN)
                .setWhen(System.currentTimeMillis())
                .build();

   startForeground(notificationId, notification);
  ```
  b. 然后才开始发正式的Notification内容：
```java
Notification notification = new NotificationCompat.Builder(context, OtherNotificationChannel.CHANNEL_ID)
                .setColor(context.getResources().getColor(R.color.color_primary))
                .setGroup(Constants.NOTIFICATION_GROUP)
                .setLocalOnly(true)
                .setOngoing(true)
                .setOnlyAlertOnce(true)
                .setPriority(Notification.PRIORITY_DEFAULT)
                .setSmallIcon(Constants.APK_DOWNLOAD_NOTIFICATION_ICON)
                .setVisibility(Notification.VISIBILITY_PUBLIC)
                .setContentText("正在进行")
                .setContentTitle(info.getAppName())
                .setSmallIcon(Constants.NOTIFICATION_ICON)
                .setWhen(info.getStartTime())
                .build();
if (notification != null) {
     mNotificationManager.notify(notificationInfo.getNotificationId(), notification);
     showSummaryNotificationIfNeeded();
}
```
2. 从上面正常流程来说，第二个Notification会覆盖第一个空内容的，是不会出现这个情况，但实际上会Sometime出现。

3. 进行查看出现问题时的Notification的队列，发现第一个会晚点出现，从而覆盖第二个Notification，上面的问题点也就出现了；
```java
//显示"正在进行中"的Notification
04-01 15:13:06.316  1000  1093  1093 I notification_enqueue: [10112,30919,com.sec.android.app.yufen,100001,NULL,0,Notification(channel=Z_OTHER_NOTIFICATION_CHANNEL pri=0 contentView=null vibrate=null sound=null defaults=0x0 flags=0x10a color=0xff737ae6 groupKey=notification_group vis=PUBLIC semFlags=0x0 semPriority=0 semMissedCount=0),0,NULL]

//进行启动前台服务时Notification；

04-01 15:13:06.318  1000  1093  1093 I notification_enqueue: [10112,30919,com.sec.android.app.yufen,100001,NULL,0,Notification(channel=Z_OTHER_NOTIFICATION_CHANNEL pri=-2 contentView=null vibrate=null sound=null defaults=0x0 flags=0x158 color=0xff737ae6 groupKey=notification_group vis=PUBLIC semFlags=0x0 semPriority=0 semMissedCount=0),0,NULL] 
```

### 解决方案：

方案一： 不应该分两个Notification， 直接合并成一个Notification就好; 

方案二： 在第一个Notification中也加上和第二个Notification一样内容就OK了；
