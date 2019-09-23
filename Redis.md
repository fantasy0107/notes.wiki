[windwows 安裝](https://marcus116.blogspot.com/2019/02/how-to-install-redis-in-windows-os.html)  


[redis-command](https://redis.io/commands#generic)    
[redis-key-naming-conventions](https://stackoverflow.com/questions/6965451/redis-key-naming-conventions)     
[cheatSheet](https://www.cheatography.com/tasjaevan/cheat-sheets/redis/)      

[資料庫的好夥伴：Redis](https://blog.techbridge.cc/2016/06/18/redis-introduction/)   
```
使用 : 去區分

"object-type:id:field" 
"user:1000:password"
"comment:1234:reply.to" -> 多個字組成時用 .
```

## create
```  
SET key  value
```

## read
```
GET key
```


## update
```  
SET key  value // 再重新 set 一次有值的 key 就會更新 
```

## delete
```
DEL key1 key2 key3
```

