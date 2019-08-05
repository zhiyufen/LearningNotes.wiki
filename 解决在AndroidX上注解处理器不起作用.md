只需要把compiler的模块的配置
更新如下：

```xml
dependencies {
    implementation fileTree(dir: 'libs', include: ['*.jar'])
    implementation project(path: ':debugmenu_annotation')
    annotationProcessor'com.google.auto.service:auto-service:1.0-rc4'
    compileOnly'com.google.auto.service:auto-service:1.0-rc4'
    implementation"com.squareup:javapoet:1.9.0"
}
```