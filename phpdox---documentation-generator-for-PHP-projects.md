# composer安裝 
```
composer require --dev theseer/phpdox 
```

# 設定檔

```
.\vendor\bin\phpdox --skel > phpdox.xml.dist
```

# phpdox.xml.dist 設定

```
<project name="phpdox" source="${basedir}/src" workdir="${basedir}/build/phpdox/xml">
...
<generator output="${basedir}/docs">
```
source 是要分析的目錄  
output 文件產生的地方 

# 畫面

![](https://diverbox.org/storage/uploaded/images/0b7269c0-01e7-11e8-ac30-9173ac93ba64.jpg)

然後就會列出目錄底下相關的namespaces, classes等等

## Classes

![](https://diverbox.org/storage/uploaded/images/61b14680-01e8-11e8-9092-513ecdcd3b06.jpg)
在classes的部分會顯示有哪些methods還有這些methods的描述等等

# 結論
主要是幫助自己在開發的時候, 不要相同的邏輯又寫一次

# 參考
[phpdox github](https://github.com/theseer/phpdox)