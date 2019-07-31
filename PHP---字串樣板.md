# 作用
1. 比對(也可用於從字串抽出資訊)
1. 把比對出來的文字替換為新文字
1. 把字串分作小段置於陣列

```php       
// 開頭為cow
preg_match('/^cow /', 'Dave was a cowhand'); // 回傳false
preg_match('/^cow /', 'cowabunga!'); // 回傳true
``` 