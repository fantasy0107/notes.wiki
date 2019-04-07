# 快捷鍵
[mac](https://code.kpman.cc/2014/10/14/sublime-text-3-mac-%E6%8C%87%E5%8D%97/)
```
cmd + o -> 開啟專案
cmd + p + 輸入檔名 -> 找檔案
cmd + p + ":" + 行數 -> 到特定行數
cmd + (shift) + f -> 搜尋
```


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