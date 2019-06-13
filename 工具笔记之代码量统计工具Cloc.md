&emsp;&emsp;CLOC(Count Lines of Code)，是一个可以统计多种编程语言中空行、评论行和物理行的工具。这个工具还是蛮实用的，可以帮我们快速了解一个项目中代码的信息。

&emsp;&emsp;官网：https://github.com/AlDanial/cloc

### 安装
&emsp;&emsp; Redhat下安装
```
yufenzhi@yufenzhi-Ubuntu:~$ yum install cloc 
```
&emsp;&emsp; UBuntu下安装
```
yufenzhi@yufenzhi-Ubuntu:~$ sudo apt-get install cloc
```

### 使用

1. 统计当前文件夹代码量
```
	cloc ./
```

2. 统计排除当前目录下的某个文件夹的代码量
```
	cloc ./ --exclude-dir=buildFile
```

3. 统计特定文件的代码量
```
	cloc -by-file src
```

4. 查看cloc的使用文档
```
	cloc --help/ 
```