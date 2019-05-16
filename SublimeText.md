# mac 快捷鍵
[mac](https://code.kpman.cc/2014/10/14/sublime-text-3-mac-%E6%8C%87%E5%8D%97/)
```
cmd + o -> 開啟專案
cmd + p + 輸入檔名 -> 找檔案
cmd + p + ":" + 行數 -> 到特定行數
cmd + (shift) + f -> 搜尋
```

# windows 快捷鍵
```
alt + - -> 上一個滑鼠游標位置
alt + shift + - -> 下一個滑鼠游標位置
ctrl + g - 到某一行
ctrl +  \` - 命令列
ctrl + p - 找檔案
ctrl + f - 在檔案內找字
ctrl +shift + f - 在所有檔案裡面找字
ctrl + shift + p - 套件相關
ctrl + [ 或 ] - 縮排
```
[Sublime Text 基礎熱鍵表](https://www.camdemy.com/media/6211)


# sftp upload

# ssh-keygen
```
/c/Users/man/.ssh/FileName
```
> 產生公私鑰 公鑰副檔名為pub

# config
```
Host host_path
    User Test
    IdentityFile C:/Users/Test/.ssh/test(private key)
```

# .gitignore
```
sftp-config.json
```

# 安裝sftp(sublime text套件)

# Putty keygenerator 
+ [下載puttygen](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html)
+ import 私鑰
+ save private key

# 設定sftp-config.json
```
 "host",
 "user",//帳號
 "remote_path",//遠端的Laravel目錄
 "ssh_key_file"//ppk私鑰
```

# ssh host_path


# ReactNative 相關套件

[套件相關](https://www.jianshu.com/p/0427629bd111)
React ES6 Snippets - 語法提示
eslint -  
[airbnb 相關的eslint 設定](https://github.com/doasync/eslint-config-airbnb-standard)
```
npm install --global eslint-config-airbnb-standard

Sublime Text 3

# SublimeLinter
"paths": {
    "linux": [
        "~/.nvm/versions/node/v8.8.1/bin"
    ],
    "osx": [],
    "windows": ["%AppData%\\npm"]
}

// airbnb
.eslintrc
{
  "extends": ["airbnb-standard"]
}  

// 只檢查沒用到的變數
.eslintrc
{
    "parser": "babel-eslint",
    "env":
    {
        // I write for browser
        "browser": true,
        // in CommonJS
        "node": true,
        "es6" : true
    },
    // To give you an idea how to override rule options:
    "rules":
    {
        "no-unused-vars": ["error", { "vars": "all", "args": "after-used", "ignoreRestSiblings": false }]
    }
}
```

- DocBlockr - PHP註解
- [PHPCS有example-settings](https://github.com/benmatselby/sublime-phpcs) - PHP的PSR2 
- jsFormat - 排 js code
- sftp - 上傳到遠端主機
- phpmd - [檢查沒有用到的變數等等 有整合到 phpcs 裝到 dev]() 
> composer require --dev phpmd/phpmd