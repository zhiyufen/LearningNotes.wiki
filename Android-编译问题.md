
## 编译APK失败
#### Q: Android app编译时 Sync是可以成功， 但进行Build apk时会出现异常： java.lang.RuntimeException: Unable to pre-dex …, 详细Log如下：
```
* What went wrong:
Execution failed for task ':app:transformClassesWithDexForDebug'.
> com.android.build.api.transform.TransformException: java.lang.RuntimeException: java.lang.RuntimeException: Unable to pre-dex 'C:\Users\Zhiyufen\.android\build-cache\ba49438c81d58ce02a0ad3bf2eeeeea506a2e242\output\jars\classes.jar' to 'D:\Git_Source\xxxxx\app\build\intermediates\pre-dexed\debug\classes_f139236cd1211f25aa04a3e0afd75a9fefb4deb1.jar'

```
#### 解决方案：

a. File > Project structure > SDK location; 

b. 更改 JDK location 为 C:\Program Files\Java\jdk1.8.0_191（视个人安装版本而定）