# Android笔记之JSONObject解析json数据

## JSON简介 
&emsp;&emsp;JavaScript 对象表示法（JavaScript Object Notation），是轻量级的文本数据交换格式。其作用和xml有点类似，但是 比 XML 更小、更快，更易解析。JSON 解析器和 JSON 库支持许多不同的编程语言。

### JSON数据类型
&emsp;&emsp;Number， String， Boolean，Array,  Object, null; 

##  简单读取例子

### 第一种数据：
Json数据：
```xml
{
	"name": "Tom",
	"age": "15"
}, {
	"name": "Jie",
	"age": "28"
}, {
	"name": "Zhi",
	"age": "30"
}
```
实现读取代码：
```java
        try {
            JSONObject object = new JSONObject(jsonData);
            String name = object.getString("name");
            int age = object.getInt("age");
        } catch (JSONException e) {
            e.printStackTrace();
        }

```

### 第二种数据：
```xml
[
	{
		"name":"Tom" ,
		"age":"15"
	},
	{
		"name":"Jie" ,
		"age":"28"
	},
	{
		"name":"Zhi",
		"age":"30"
	}
]
```
这组数据与上面数据相关只是[]， 但添加[]就是数组了， 不再是对象， 读取的方式就有变量了；

实现读取代码：
```java
        List<String> nameList= new ArrayList<>();
        List<Intege> sexList= new ArrayList<>();
        try {
            JSONArray jsonArray = new JSONArray(jsonData);
            for (int i = 0; i < jsonArray.length(); ++i) {
                JSONObject object = (JSONObject) jsonArray.get(i);
                nameList.add(object.getString("name"));
                sexList.add(object.getInt("age"));
            }
        } catch (JSONException e) {
            e.printStackTrace();
        }
```

### 第三种数据：
```xml
{
	"Human": [
		{
			"name":"Tom" ,
			"age":"15"
		},
		{
			"name":"Jie" ,
			"age":"28"
		},
		{
			"name":"Zhi",
			"age":"30"
		}
	],
	"Superman":"IronMan",
	"Animal": {
		"name":"Cat" ,
		"age":"3"
	}
}
```
实现读取代码：
```java
             String jsonData ="{\n" +
                "\t\"Human\": [\n" +
                "\t\t{\n" +
                "\t\t\t\"name\":\"Tom\" ,\n" +
                "\t\t\t\"sex\":\"male\"\n" +
                "\t\t},\n" +
                "\t\t{\n" +
                "\t\t\t\"name\":\"Jie\" ,\n" +
                "\t\t\t\"sex\":\"female\"\n" +
                "\t\t},\n" +
                "\t\t{\n" +
                "\t\t\t\"name\":\"Zhi\",\n" +
                "\t\t\t\"sex\":\"male\"\n" +
                "\t\t}\n" +
                "\t],\n" +
                "\t\"Superman\":\"IronMan\",\n" +
                "\t\"Animal\": {\n" +
                "\t\t\"name\":\"Tom\" ,\n" +
                "\t\t\"sex\":\"male\"\n" +
                "\t}\n" +
                "}";
        if (TextUtils.isEmpty(jsonData)) return null;

        try {
            JSONObject object = new JSONObject(jsonData);

            String superMan = object.getString("Superman");

            List<String> nameList = new ArrayList<>();
            List<Intege> sexList = new ArrayList<>();
            JSONArray humanArray = object.getJSONArray("Human");
            for (int i = 0; i < humanArray.length(); ++i) {
                JSONObject people = (JSONObject) humanArray.get(i);
                nameList.add(people.getString("name"));
                sexList.add(people.getInt("age"));
            }

            JSONObject animalObject = (JSONObject)object.getJSONObject("Animal");
            String name = animalObject.getString("name");
        } catch (JSONException e) {
            e.printStackTrace();

        }
```

## 简单创建json例子:
实现：
```java
                JSONObject body = null;
        try {
            body = new JSONObject();
            body.put("Superman", "IronMan");


            JSONObject animalObject = new JSONObject();
            animalObject.put("name", "Cat");
            animalObject.put("age", "3");
            body.put("Animal", animalObject);

            JSONArray humanArray = new JSONArray();
            JSONObject tomObject = new JSONObject();
            tomObject.put("name", "Tom");
            tomObject.put("age", "15");

            JSONObject jieObject = new JSONObject();
            jieObject.put("name", "Jie");
            jieObject.put("age", "28");

            JSONObject zhiObject = new JSONObject();
            zhiObject.put("name", "Zhi");
            zhiObject.put("age", "30");

            humanArray.put(tomObject);
            humanArray.put(jieObject);
            humanArray.put(zhiObject);
            body.put("Human", humanArray);
        } catch (JSONException e) {
            e.printStackTrace();
        }
```

生成的数据：
```xml
{
	"Superman": "IronMan",
	"Animal": {
		"name": "Cat",
		"age": "3"
	},
	"Human": [{
		"name": "Tom",
		"age": "15"
	}, {
		"name": "Jie",
		"age": "28"
	}, {
		"name": "Zhi",
		"age": "30"
	}]
}
```