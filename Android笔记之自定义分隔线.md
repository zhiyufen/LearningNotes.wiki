## 制定分隔线的Drawable

```xml
<?xml version="1.0" encoding="utf-8"?>
<layer-list xmlns:android="http://schemas.android.com/apk/res/android">
    <item >
        <shape>
            <solid android:color="#fcfcfc"/>
        </shape>
    </item>
    <item
        android:right="24dp"
        android:left="24dp">
        <shape>
            <solid android:color="#dcdcdc" />
        </shape>
    </item>
</layer-list>
```

###  在代码中设置分隔线

```java
    @Override
    protected void onResume() {
        super.onResume();
        ListView listview = findViewById(android.R.id.list);
        if (listview != null) {
            listview.setDivider(this.getResources().getDrawable(R.drawable.debug_settting_divider));
            listview.setDividerHeight(1);
        }
    }
```

