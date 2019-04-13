# Android问题笔记之Popup Window会闪烁一下当Activity再次Resume

### 问题现象

路径： 显示Popup Window  -->  点击Home键 -->  再次点击 显示Popup Window的应用程序  --> 查看现象

现象： Popup Windows会再次执行进入动画

### 问题分析 

WindowManage对PopupWindow的绘制机制， 当PopupWindow存在进入动画时， 当Activity再次Resume， WindowNamager会再次执行Popup Window的进入动画。

下面为未修复前的添加动画的代码：
```java
//MyPopupWindow.java
 mPopupWindow.setAnimationStyle(R.style.PopupAnimation);

//style.xml
       <!-- Style for animating popup. -->
    <style name="PopupAnimation">
        <item name="android:windowEnterAnimation">@anim/popup_fade_in</item>
        <item name="android:windowExitAnimation">@anim/popup_fade_out</item>
    </style>

//popup_fade_in.xml
<?xml version="1.0" encoding="utf-8"?>
<set xmlns:android="http://schemas.android.com/apk/res/android">
    <translate
        android:duration="300"
        android:fromYDelta="50%p"
        android:toYDelta="0"/>
    <alpha
        android:duration="300"
        android:fromAlpha="0.0"
        android:toAlpha="1.0"/>
</set>

//popup_fade_out.xml
<set xmlns:android="http://schemas.android.com/apk/res/android">
    <translate
        android:duration="300"
        android:fromYDelta="0"
        android:toYDelta="50%p"/>
    <alpha
        android:duration="300"
        android:fromAlpha="1.0"
        android:toAlpha="0.0"/>
</set>
```
### 解决方案

#### 方案一(网上找到的)

当Activity Pause时， 设置Popup window动画为0（去掉动画效果）， 然后等Activity再次Resume时， 会因为没动画， 从而不会执行进入动画，因此也不会有闪烁现象出来；同时resume后200毫秒后，再次设置动画就行；

修复代码(顺便解决快速锁屏/亮屏时的bug)：
```java
private boolean mIsPause = false; 
@Override
    public void onPause() {
        if (mPopupWindow != null && mPopupWindow.isShowing()) {
            mPopupWindow.setAnimationStyle(0);
            mPopupWindow.update();
        }
        mIsPause = true;
    }

    @Override
    public void onResume() {
        if (mPopupWindow != null) {
            mHandler.postOnUiThreadDelayed(new Runnable() {
                @Override
                public void run() {
                    // If unlock screen very quickly after locked screen, The MainActivity will call
                    // onResume two time (Call sequence: onResume() --> onPause() --> onResume());
                    // So don't set animation if activity pause again;
                    if (!mIsPause && mPopupWindow != null) {
                        mPopupWindow.setAnimationStyle(R.style.xxxPopupAnimation);
                        mPopupWindow.update();
                    }

                }
            }, 200);
        }
        mIsPause = false;
    }
}
```
虽然上述方案可以解决该问题， 但在我们项目中，我们并不允许MainActivity中添加这类代码， 主要原因我们MainActivity是整个应用的主界面，里面功能太多，并且这样耦合度太高了, 无法适用到项目中。

#### 方案二

在PopupWindow显示时， 设置其进入动画， 但显示完后，去掉进入动画，设置其退出动画，这样同样能解决再次进入Activity时，不会执行进入动画（因为已经没有进入动画）；

1. 先分开PopupWindow的进入退出动画;
```xml
    <!-- style.xml -->
    <!-- Style for animating  popup. -->
    <style name="PopupEnterAnimation">
        <item name="android:windowEnterAnimation">@anim/popup_fade_in</item>
    </style>
    <style name="PopupExitAnimation">
        <item name="android:windowExitAnimation">@anim/popup_fade_out</item>
    </style>
```

2. 在显示Windows时， 设置进入动画，然后500毫秒后再设置为退出动画；
```java
    /**
     * Update the popup window position base on the screen's rotation
     * and the navigation bar's height.
     */
    private void updatePopupAtLocation() {
        int marginBottom = mActivity.getResources()
                .getDimensionPixelOffset(R.dimen.margin_bottom);
        mPopupWindow.setAnimationStyle(R.style.PopupEnterAnimation);
        mPopupWindow.showAtLocation(mAnchorView, Gravity.BOTTOM, 0, marginBottom );
        ...
        Handler delayHandler = new Handler();
        delayHandler.postDelayed(new Runnable() {
            @Override
            public void run() {
                mPopupWindow.setAnimationStyle(R.style.PopupExitAnimation);
                mPopupWindow.update();
            }
        }, 500);
    }
```


