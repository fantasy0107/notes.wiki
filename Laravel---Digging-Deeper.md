# `Collection` 
> 方便對 array 進行操作

## 使用 
``` 
$collection = collect([1, 2, 3]);
```

## 相關可以用 collection 方法

1. 關聯 hasMany回傳
1. Eloquent get()

# 好用的方法
[Available methods](https://laravel.com/docs/5.5/collections#method-pluck)

##  each 
> 瀏覽整個 collection 的 item

```
$collection = $collection->each(function ($item, $key) {
    //
});
```

## map
> 瀏覽整個 collection 的 item 產生新的 collection

```
$collection = collect([1, 2, 3, 4, 5]);

$multiplied = $collection->map(function ($item, $key) {
    return $item * 2;
});

$multiplied->all();

// [2, 4, 6, 8, 10]
```

## first
> 回傳第一個 item

```
collect([1, 2, 3, 4])->first();
```

## firstWhere 
> 回傳第一個符合條件的 item

```
$collection->firstWhere('age', '>=', 18);
```

## groupBy
> 根據 key 去分類 item

```
$grouped = $collection->groupBy('account_id');
```

## last
> 最後一個 item

```
collect([1, 2, 3, 4])->last();
```

## max
> item 最大值

```
$max = collect([['foo' => 10], ['foo' => 20]])->max('foo');
```

## pluck
> 取的某個 key 的 collection 

```
$plucked = $collection->pluck('name');

```

## pop 
> 拿出最後一個 item

```
$collection->pop();
```

## push
> 新增 item 到 collection 的尾巴

## sortBy
> 排序 collection 根據 key ASC

```
$sorted = $collection->sortBy('price');
```

## sortByDesc
>  排序 collection 根據 key DESC

## unique
> 回傳所有 unique 的 item

```
$unique = $collection->unique('brand');
```

## values
> 重新排序 collection 的 key 

```
$values = $collection->values();
```

## where
> 像 sql 的 where 一樣

```
$filtered = $collection->where('price', 100);
```

## whereIn
> 當 key 為某個數值時拿出相關的 item

```
$filtered = $collection->whereIn('price', [150, 200]);
```

## concat
> 增加 array 或 collection 到指定的 collection 尾巴

```
$concatenated = $collection->concat(['Jane Doe'])->concat(['name' => 'Johnny Doe']);
```

## contains
> 有沒有存在值在 collection array 裡面

```
$collection->contains('key', 'value');
```

## has 
> 有沒有這個collection 的 key

```
$collection->has('product');
```


# `Artisan Console`
# 指令儲存路徑
``` 
app/Console/Commands
```

# 建立指令

```
php artisan make:command SendEmails
```

# 指令結構

1. signature 輸入指令的方式
2. description  指令描述

上面這兩個 property 會顯示在list指令  

handle 則是當你執行指令時做的事情  

# 定義輸入
可能會需要 arguments 或 options  

## arguments

```
需要 user
protected $signature = 'email:send {user}';

// Optional argument...
email:send {user?}

// Optional argument with default value...
email:send {user=foo}
```

## options

```
protected $signature = 'email:send {user} {--queue}';

//Options With Values
protected $signature = 'email:send {user} {--queue=}';

php artisan email:send 1 --queue=default

// default
email:send {user} {--queue=default}
```

# 取得輸入

```
public function handle()
{
    $userId = $this->argument('user');
    
    //取得 arguments  Array
    $arguments = $this->arguments();
    
    //特定 option
    $queueName = $this->option('queue');
    
    //全部option
    $options = $this->options();
}
```

# 詢問
## 一般
```
public function handle()
{
    $name = $this->ask('What is your name?');
}
```
# 輸出錯誤
```
public function handle()
{
    $this->error('Something went wrong!');
}
```

## 會隱藏輸入
```
$password = $this->secret('What is the password?');
```

# 註冊command
所有在 app/Console/Commands 底下的都會被自動註冊