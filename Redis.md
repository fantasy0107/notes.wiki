>  in-memory 的 key-value database，因此常常被用在需要快取（Cache）一些資料的場合

[windwows 安裝](https://marcus116.blogspot.com/2019/02/how-to-install-redis-in-windows-os.html)  
[redis-command](https://redis.io/commands#generic)    
[redis-key-naming-conventions](https://stackoverflow.com/questions/6965451/redis-key-naming-conventions)     
[cheatSheet](https://www.cheatography.com/tasjaevan/cheat-sheets/redis/)      
[資料庫的好夥伴：Redis](https://blog.techbridge.cc/2016/06/18/redis-introduction/)   

# command
```
redis-cli info  // 顯示 redis 伺服器資訊
```

# 實際應用的場合

> key的命名
```
使用 : 去區分

"object-type:id:field" 
"user:1000:password"
"comment:1234:reply.to" -> 多個字組成時用 .
```


## Strings
```

SET key value - 新增 key / 更新
SET key  value - 再重新 set 一次有值的 key 就會更新

INCR mykey - 值 +1
DECR mykey - 值 -1

GET key - 讀取 key
```  

## Sets (S = Set 不會有重複的值)
```
SADD - Add item
SCARD  - Get size
```

## Hashes (H = Hashmap)
```
HSET - Set item
HGET - Get item
```



## Database
```
DEL key1 key2 key3 - 刪除
KEYS - 列出所有 key
EXPIRE - 設定 timeout 時間, 時間一到 key 就消失(單位是秒)
TTL - 還有多久會 timeout 
```

## Client­/Server
```
PING - Test connection
QUIT - Close connection
SELECT - 選擇資料庫 (有 16 個資料庫 ( 0-15 )，預設是第 0 個資料庫) 
```

# 概念
> 當你在儲存資料的時候，你可以新增一個 Expire time 的參數，當這個時間一到之後，
> 這個 key 就會自動被清除。舉例來說，短網址的 expire 可  
> 以設定成 7 天，當某個網址 7 天內都沒有被任何使用者訪問的話，就會自動被刪除。  

> 這樣的好處是你可以減少記憶體的使用量，只保持某些「熱資料」會存在 Redis，其他比較冷門、
> 不常被訪問的數據，就存在 Database，等到被訪問的時候再寫到 Redis 即可。
