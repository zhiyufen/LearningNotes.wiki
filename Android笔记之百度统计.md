### 百度统计简介
&emsp;&emsp;百度移动统计是数据智能时代移动端全形态的专业、免费数据统计与分析平台。用户可以通过移动统计解决以下问题：
1. 监控业务数据：通过平台预定义的报表，实现对产品日常运营核心业务数据的精准监控，满足企业管理、运营和数据分析人员的日常数据统计需求。
2. 辅助崩溃修复：通过错误报表监测产品稳定性，帮助研发人员快速定位bug，提升修复研发效率。
3. 洞悉用户特征：结合用户管理与百度人群画像数据，帮助客户更好地分析洞察用户，是营销人员制定营销策略实现用户增长的重要依据。
4. 优化产品迭代：从页面、事件、路径转化等数据反馈的信息中获悉用户对产品功能和体验的反馈，是产品经理思考产品迭代优化的科学标尺。
5. 精准用户触达：基于时间、设备、使用行为等近20个维度进行人群定向，生成精准人群包在主流第三方推送平台进行推送。

详细请参考： https://mtj.baidu.com/static/userguide/book/chapter0/mtjintro.html

### 百度统计集成

&emsp;&emsp;无埋点SDK 极速接入请参考：https://mtj.baidu.com/static/userguide/book/android/sdk/online.html

&emsp;&emsp;手动埋点SDK 极速接入请参考：https://mtj.baidu.com/static/userguide/book/android/sdk/gradle.html

### 基础API配置
&emsp;&emsp; https://mtj.baidu.com/static/userguide/book/android/bconfig/api.html

&emsp;&emsp; 其中有通过setSendLogStrategy(activity, SendStrategyEnum.APP_START, 1, false)用于设置日志发送策略。其中第二个参数可选为：SendStrategyEnum.APP_START SendStrategyEnum.ONCE_A_DAY SendStrategyEnum.SET_TIME_INTERVAL；
这个参数在第二个参数选择SendStrategyEnum.SET_TIME_INTERVAL时生效、 取值。为1-24之间的整数，以小时为单位；四个参数：表示是否仅支持wifi下日志发送，若为true，表示仅在wifi环境下发送日志；若为false，表示可以在任何联网环境下发送日志；

```java

    /**
     * Initialize Analytics.
     *
     * @param context Context
     */
    public static void initialize(Context context) {
        StatService.setDebugOn(false);
        StatService.setAppChannel(context, "sflow", true);
		StatService.setSessionTimeOut(30);
        StatService.setLogSenderDelayed(10);
        StatService.setSendLogStrategy(context, SendStrategyEnum.APP_START, 1, false);
        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.M) {
            StatService.enableDeviceMac(context, false);
        }
        StatService.start(context);
    }
```

### 高级配置
&emsp;&emsp;有些配置在此略过；
#### 事件配置
&emsp;&emsp;事件分析目前包括两种类型的事件分析，有时长的事件统计和无时长的事件统计。

	事件分析的eventId和attribue参数，需要先在百度移动统计网页上进行配置，详细配置步骤参见参数申请部分。
	eventLabel参数，无需在web端配置，可以直接SDK传入即可，但是eventLabel应该传入的是有限的数据（即数据可枚举，比如性别等有实际含义可枚举的数据）。

##### 无时长事件分析
&emsp;&emsp;记录一次事件的发生(eventId请在网站上创建和对应的attribute的key请在网站上创建，未创建的evenId和key将无法统计。)。
```java
// 不指定事件发生次数，默认为1
StatService.onEvent(Context context, String eventId, String label);
// 指定事件发生次数
StatService.onEvent(Context context, String eventId, String label, int acc);
// 如果需要传入自定义事件属性参数，调用此方法
StatService.onEvent(Context context, String eventId, String label, int acc, Map<String, String> attributes) ;

```
参数说明：
```
 @param eventId 事件Id，提前在网站端创建
 @param eventLabel 事件标签，附加参数，不能为空字符串
 @param acc 事件发生次数
 @param attributes 事件属性，对应的key需要在网站上创建，注意：key，value只接受String

```

##### 固定时长事件分析
&emsp;&emsp;记录一次固定时长事件的发生，适用于可以提前预知事件发生的时长的情况。举例：为了统计图片查看时长，假定浏览时长3000ms，在图片点击放大响应事件函数中埋点StatService.onEventDuration(this, "浏览", "图片", 3000)

```java
StatService.onEventDuration(Context context, String eventId, String label, long milliseconds);
// 如果需要传入自定义事件属性参数，调用此方法
StatService.onEventDuration(Context context, String eventId, String label, long milliseconds, Map<String, String> attributes);
```
参数说明：
```
 @param eventId 事件Id，提前在网站端创建
 @param eventLabel 事件标签，附加参数，不能为空字符串
 @param duration 已知的自定义事件时长，单位为毫秒（ms）
 @param attributes 事件属性，对应的key需要在网站上创建，注意：key，value只接受String
```

##### 自定义时长事件分析
&emsp;&emsp;记录一次事件发生的起始和结束，并自动计算事件发生的时长。其中eventId和label均相同的配对调用，才是一次有效调用。举例：为了统计视频播放时长，在视频开始播放和暂停分别埋点：StatService.onEventStart(this, "视频A", "动漫")，StatService.onEventEnd(this, "视频A", "动漫")

```java
// 先调用start
StatService.onEventStart(Context context, String eventId, String label);
// 无需传入事件属性数据，调用
StatService.onEventEnd(Context context, String eventId, String label);
// 传入事件属性数据，调用
StatService.onEventEnd(Context context, String eventId, String label, Map<String, String> attributes);
```

#### 页面配置
&emsp;&emsp;页面分析主要记录用户进入一个页面和退出一个页面的，并以此来追踪用户的页面访问路径。建议在各个Activity中都添加Api调用统计，以增强对App的监控，同时提升对自定义事件、用户类型等数据的绑定准确度。

##### Activity页面API
```java
// 建议在`Activity`的`onResume`函数中调用
StatService.onResume(Context context);
// 建议在`Activity`的`onPause`函数中调用
StatService.onPause(Context context);
```
##### 自定义页面API
&emsp;&emsp;记录自定义页面访问情况, 比如Fragment.

```java
// 建议在`自定义页面`的页面开始函数中调用
StatService.onPageStart(Context context, String pageName);
// 建议在`自定义页面`的页面结束函数中调用
StatService.onPageEnd(Context context, String pageName);
```

#### 例子

```java
/**
 * BaiduLogging class to collect Baidu Analytics data.
 */
public class BaiduLogging {
    private static final String TAG = "BaiduLogging";
    // Set to true to enable debug toast. Avoid in production builds.
    // NOTE: always check in as false.
    private static final boolean DEBUG = false;
    private static final Object INSTANCE_LOCK = new Object();
    private static BaiduLogging sInstance;
    private static boolean sInitialized = false;

    private BaiduLogging() {
    }

    public static BaiduLogging getInstance() {
        synchronized (INSTANCE_LOCK) {
            if (sInstance == null) {
                sInstance = new BaiduLogging();
            }
        }
        return sInstance;
    }

    /**
     * Initialize Baidu's Analytics.
     *
     * @param application Application
     */
    public static void initialize(Application application) {
        StatService.setDebugOn(DEBUG);
        StatService.setAppChannel(application, "sflow", true);
        StatService.setLogSenderDelayed(10);
        StatService.setSendLogStrategy(application, SendStrategyEnum.APP_START, 1, false);
        StatService.enableDeviceMac(application, false);
        StatService.start(application);
        sInitialized = true;

        application.registerActivityLifecycleCallbacks(mActivityLifecycleCallbacks);
    }

    /**
     * Non-time event analysis.
     *
     * @param eventName Event Id.
     * @param detail    Event tag, additional parameters.
     */
    public static void sendEventLog(String eventName, String detail) {
        if (!isInitialized()) return;
        if (TextUtils.isEmpty(eventName) || TextUtils.isEmpty(String.valueOf(detail))) {
            Log.d(TAG, "sendEventLog: eventName or detail is empty");
            return;
        }
        if (DEBUG) {
            String msg = String.format("sendEventLog\neventName : %s; detail: %s ",
                    eventName, detail);
            showToastMsg(msg);
        }
        final Context context = SFlowApplication.getInstance();
        StatService.onEvent(context, eventName, detail);
    }

    /**
     * Non-time event analysis.
     *
     * @param eventName Event Id.
     * @param detail    Event tag, additional parameters.
     */
    public static void sendEventLog(String eventName, int detail) {
        if (!isInitialized()) return;
        if (TextUtils.isEmpty(eventName) || TextUtils.isEmpty(String.valueOf(detail))) {
            Log.d(TAG, "sendEventLog: eventName or detail is empty");
            return;
        }
        if (DEBUG) {
            String msg = String.format("sendEventLog\neventName : %s; detail: %d ",
                    eventName, detail);
            showToastMsg(msg);
        }
        final Context context = SFlowApplication.getInstance();
        StatService.onEvent(context, eventName, String.valueOf(detail));
    }

    /**
     * Non-time event analysis.
     * If you need upload the account of event happening. Plz using this.
     *
     * @param eventName Event Id.
     * @param detail    Event tag, additional parameters.
     * @param account   Account of event happening.
     */
    public static void sendEventLog(String eventName, String detail, int account) {
        if (!isInitialized()) return;
        if (TextUtils.isEmpty(eventName) || TextUtils.isEmpty(detail)) {
            Log.d(TAG, "sendEventLog: eventName or detail is empty");
            return;
        }
        if (DEBUG) {
            String msg = String.format("sendEventLog\neventName : %s; detail: %s; account: %d",
                    eventName, detail, account);
            showToastMsg(msg);
        }
        final Context context = SFlowApplication.getInstance();
        StatService.onEvent(context, eventName, detail, account);
    }

    /**
     * Non-time event analysis.
     * If you want to upload the custom event attribute parameters, Plz using this function.
     *
     * @param eventName  Event Id.
     * @param detail     Event tag, additional parameters.
     * @param account    Account of event happening.
     * @param attributes Event attributes
     */
    public static void sendEventLog(String eventName, String detail, int account,
                                    Map<String, String> attributes) {
        if (!isInitialized()) return;
        if (TextUtils.isEmpty(eventName) || TextUtils.isEmpty(detail)
                || attributes == null || attributes.isEmpty()) {
            Log.d(TAG, "sendEventLog: eventName or detail or attributes is empty");
            return;
        }
        if (DEBUG) {
            String msg = String.format("sendEventLog\neventName : %s; detail: %s; account: %d"
                            + "\nattributes: %s", eventName, detail, account, attributes.toString());
            showToastMsg(msg);
        }
        final Context context = SFlowApplication.getInstance();
        StatService.onEvent(context, eventName, detail, account, attributes);
    }

    /**
     * Fixed-time event analysis.
     *
     * @param eventName    Event id.
     * @param detail       Event tag.
     * @param milliseconds The total time of event(Milli seconds).
     */
    public static void sendEventDurationLog(String eventName, String detail, long milliseconds) {
        if (!isInitialized()) return;
        if (TextUtils.isEmpty(eventName) || TextUtils.isEmpty(detail)) {
            Log.d(TAG, "sendEventDurationLog: eventName or detail is empty");
            return;
        }
        if (DEBUG) {
            String msg = String.format("sendEventDurationLog\neventName : %s; detail: %s; milliseconds: %l",
                    eventName, detail, milliseconds);
            showToastMsg(msg);
        }
        final Context context = SFlowApplication.getInstance();
        StatService.onEventDuration(context, eventName, detail, milliseconds);
    }

    /**
     * Customized-time event analysis.
     * <p>
     * Call this function when event start to track;
     * Using with {@link #sendEventLogEnd}
     * After call end event, it will auto calculate the duration of event.
     *
     * @param eventName Event id
     * @param detail    Event tag.
     */
    public static void sendEventLogStart(String eventName, String detail) {
        if (!isInitialized()) return;
        if (TextUtils.isEmpty(eventName) || TextUtils.isEmpty(detail)) {
            Log.d(TAG, "sendEventLogStart: eventName or detail is empty");
            return;
        }
        if (DEBUG) {
            String msg = String.format("sendEventLogStart\neventName : %s; detail: %s",
                    eventName, detail);
            showToastMsg(msg);
        }
        final Context context = SFlowApplication.getInstance();
        StatService.onEventStart(context, eventName, detail);
    }

    /**
     * Customized-time event analysis.
     * <p>
     * Call this function when event end to track;
     * Using with {@link #sendEventLogStart}.
     * After call end event, it will auto calculate the duration of event.
     *
     * @param eventName Event id
     * @param detail    Event tag.
     */
    public static void sendEventLogEnd(String eventName, String detail) {
        if (!isInitialized()) return;
        if (TextUtils.isEmpty(eventName) || TextUtils.isEmpty(detail)) {
            Log.d(TAG, "sendEventLogEnd: eventName or detail is empty");
            return;
        }
        if (DEBUG) {
            String msg = String.format("sendEventLogEnd\neventName : %s; detail: %s",
                    eventName, detail);
            showToastMsg(msg);
        }
        final Context context = SFlowApplication.getInstance();
        StatService.onEventEnd(context, eventName, detail);
    }

    /**
     * For custom page event analysis.
     * <p>
     * When start track a page.
     *
     * @param pageName Page name
     */
    public static void sendPageLogStart(String pageName) {
        if (!isInitialized()) return;
        if (TextUtils.isEmpty(pageName)) {
            Log.d(TAG, "sendPageLogStart: pageName is empty");
            return;
        }
        if (DEBUG) {
            String msg = String.format("sendPageLogStart\npageName : %s", pageName);
            showToastMsg(msg);
        }
        final Context context = SFlowApplication.getInstance();
        StatService.onPageStart(context, pageName);
    }

    /**
     * For custom page event analysis.
     * <p>
     * When track a page end.
     *
     * @param pageName Page name
     */
    public static void sendPageLogEnd(String pageName) {
        if (!isInitialized()) return;
        if (TextUtils.isEmpty(pageName)) {
            Log.d(TAG, "sendPageLogStart: pageName is empty");
            return;
        }
        if (DEBUG) {
            String msg = String.format("sendPageLogStart\npageName : %s", pageName);
            showToastMsg(msg);
        }
        final Context context = SFlowApplication.getInstance();
        StatService.onPageEnd(context, pageName);
    }

    /**
     * Record Activity page access event.
     * <p>
     * For fragment page and customized page event, Plz using {@link #sendPageLogStart#sendPageLogEnd }
     */
    private static Application.ActivityLifecycleCallbacks mActivityLifecycleCallbacks
            = new Application.ActivityLifecycleCallbacks() {
        @Override
        public void onActivityCreated(Activity activity, Bundle savedInstanceState) {
        }

        @Override
        public void onActivityStarted(Activity activity) {
        }

        @Override
        public void onActivityResumed(Activity activity) {
            if (!isInitialized()) return;
            try {
                StatService.onResume(activity);
            } catch (Exception e) {
                e.printStackTrace();
            }
        }

        @Override
        public void onActivityPaused(Activity activity) {
            if (!isInitialized()) return;
            try {
                StatService.onPause(activity);
            } catch (Exception e) {
                e.printStackTrace();
            }
        }

        @Override
        public void onActivityStopped(Activity activity) {
        }

        @Override
        public void onActivitySaveInstanceState(Activity activity, Bundle outState) {
        }

        @Override
        public void onActivityDestroyed(Activity activity) {
        }
    };

    private static boolean isInitialized() {
        return sInitialized;
    }

    private static void showToastMsg(final String msg) {
        final Context context = SFlowApplication.getInstance();
        if (context == null) return;
        ThreadUtils.runOnUiThread(new Runnable() {
            @Override
            public void run() {
                Toast.makeText(context, msg, Toast.LENGTH_SHORT).show();
            }
        });
    }
}
```