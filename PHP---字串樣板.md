# 作用
1. 比對(也可用於從字串抽出資訊)
1. 把比對出來的文字替換為新文字
1. 把字串分作小段置於陣列

# 基本單元
- 一組在字串的合法字元(字母, 數字, 特定的標點符號)
- 另一組可選用的字串(ex: 'com', 'edut' .....)
- 重複次數(ex: 至少一個但不超過五個字元 )


# 特殊字元
## ^ - 開頭為 / 自字元分類[]中代表反向
```php       
// ^ - 開頭為cow
preg_match('/^cow/', 'Dave was a cowhand'); // 回傳false
preg_match('/^cow/', 'cowabunga!'); // 回傳true
```

```php
preg_match('/c[^aeiou]t/', 'Reboot chthon'); // 回傳true
```


## $ - 尾巴為
```php
// $ - 尾巴為 cow
preg_match('/cow$/', 'Dave was a cowhand'); // 回傳false
preg_match('/^cow$/', 'Don't have a cow'); // 回傳true
```

## . - 代表一個字元
```php
// . - 代表一個字元
preg_match('/c.t/', 'cat'); // 回傳true
``` 

## \ - 回歸字面意義 ex \$ \^  \. 

## [] -  字元分類
```php
preg_match('/c[aeiou]t/', 'cat'); // 回傳true
```

## | - 選擇
```php
preg_match('/cat|dog/', 'the cat rubbed my legs'); // 回傳true
```

## 重複
- ? - 0 或 1 次
- * - 0次以上
- + 1次以上
- { n } - 剛好 n次
- { n, m} - 至少n次最多 m 次
- { n, } - 至少 n 次

## - 子樣板  ()
