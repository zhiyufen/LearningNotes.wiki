&emsp;&emsp;组件化实现过程中，在库中使用butterknife的话, 会遇到很多坑，无法像app中那边简单使用；

### lib中配置butterknife

在全局的build.gradle文件中添加：
```
buildscript {
	...
    dependencies {
        classpath 'com.android.tools.build:gradle:3.4.0'
        classpath 'com.jakewharton:butterknife-gradle-plugin:9.0.0'
    }
}
```

在库的build.gradle文件中添加：
```
apply plugin: 'com.jakewharton.butterknife'

dependencies {
    ...
    compile 'com.jakewharton:butterknife:8.8.1'
    annotationProcessor 'com.jakewharton:butterknife-compiler:8.8.1'
}
```

注：有些使用gradle tool或者butterknife过低，也会导致R2识别不到， 请使用上面版本或者最新；

### 使用
1. @Bind() 修改为： @BindView()；
2. 引用View的id时， 由R 修改为 R2, 如： @Bind(R.id.button) --> @BindView(R2.id.button)；
3，从8.4.0开始， 删除了ButterKnife类的unbind方法。 改为保存ButterKnife.bind函数返回的Unbinder引用， 在onDestroy函数里调用Unbinder的unbind方法。
4. 在@OnClick(R2.id.xxx)的注解的方法中， 里面有找View id时， 要使用R.id.xxx; 
5. 用if-else代替使用switch- case 找id的；
