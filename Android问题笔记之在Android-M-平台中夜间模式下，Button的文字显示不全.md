# 在Android M 平台中夜间模式下，Button的文字显示不全；
### 问题点分析过程：	
1.  在O OS 平台上日光模式和夜间模式正常；同时M 平台上日光模式下也正常;
2. 把日光和夜间的界面用工具拉出来看， 发现两者各自view组件的宽高度都一样；
3. 后面看一下源代码setBackground()：
```java
     /**
     * Set the background to a given Drawable, or remove the background. If the
     * background has padding, this View's padding is set to the background's
     * padding. However, when a background is removed, this View's padding isn't
     * touched. If setting the padding is desired, please use
     * {@link #setPadding(int, int, int, int)}.
     *
     * @param background The Drawable to use as the background, or null to remove the
     *        background
     */
    public void setBackground(Drawable background) {
        //noinspection deprecation
        setBackgroundDrawable(background);
    }
```
上面大概意思是如果原来没有背景在的话， 无法知道原来宽高是多少；

4. 这时候查看代码发现这个Button的布局并没有在layout中设置背景，而是通过代码动态设置背景的（需求需要切换Button的背景，无法在背景中直接设置单一背景）；

### 解决方案： 
就是在layout中设置背景，同时配置背景Drawable对应日光和夜间相应字体颜色。

