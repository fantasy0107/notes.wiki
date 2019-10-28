https://sourcemaking.com/refactoring/refactorings

# 整合方法 - Composing methods
### [Extract Method](https://sourcemaking.com/refactoring/extract-method)
使用時機 : 當一個 method 太大時使用, 一個方法應該要確保做一件事情而且是做得很好,所以有太多程式瑪在一個方法時就應該將它拆成別的method


#### 問題
> 可以把片段code整合再一起 

```php
function printOwing() {
  $this->printBanner();

  // Print details.
  print("name:  " . $this->name);
  print("amount " . $this->getOutstanding());
}

```

#### 解法
> 將 code 放到新method 並且將舊有的地方用新的方法呼叫
```php 
function printOwing() {
  $this->printBanner();
  $this->printDetails($this->getOutstanding());
}

function printDetails($outstanding) {
  print("name:  " . $this->name);
  print("amount " . $outstanding);
}
```

#### 為何重構
> 一個method中有太多code, 越難知道這個方法做啥

#### 有益的地方
1. 更多可讀性的code
1. 更少的 code duplication
1. 區隔開來的code錯誤也會比較少 

#### 如何重構
1. 建立新method
1. 將舊的code複製到新method, 刪除舊有的code並且用新的呼叫方式, 找出所有variable的宣告並且將這些變數變成local variable
1. 將需要的parameter 從外部傳進來
1. 如果傳進來的 method 有改變要確定, 這表示可能需要將值回傳要確定用method 的方式呼叫和回傳

### [Inline Method](https://sourcemaking.com/refactoring/inline-method)
使用時機 : 當程式碼所代表的事情比 method name本身還清楚時

#### 問題
> 當 method body 比 mehtod 名稱更能表示意思的時候
```php
function getRating() {
  return ($this->moreThanFiveLateDeliveries()) ? 2 : 1;
}
function moreThanFiveLateDeliveries() {
  return $this->numberOfLateDeliveries > 5;
}
```

#### 解法
> 用 method body 的 code 去取代 method 呼叫的地方
```php
function getRating() {
  return ($this->numberOfLateDeliveries > 5) ? 2 : 1;
}
```

#### 為何重構
> 通常 method 的 code 不會太短, 所以有太多類似的 method 會造成困惑而且很難去整理它們

#### 有益的地方
> 當減少了不需要的method, 你的 code 會更直觀

#### 如何重構
1. 確定 method 沒有重新定義在 subclass, 如果method重新定義避這種狀況
1. 找到所有呼叫這個方法的的地方, 用 method content 去取代
1. 刪除method

### [Extract Variable](https://sourcemaking.com/refactoring/extract-variable)
使用時機 : 當條件式本身太難閱讀時, 可以用變數替代

#### 問題
> 你有一個 expression 很難了解
```php
if (($platform->toUpperCase()->indexOf("MAC") > -1) &&
     ($browser->toUpperCase()->indexOf("IE") > -1) &&
      $this->wasInitialized() && $this->resize > 0)
{
  // do something
}
```

#### 解法
> 將 expression 用變數的方式去表示它的意思
```php
$isMacOs = $platform->toUpperCase()->indexOf("MAC") > -1;
$isIE = $browser->toUpperCase()->indexOf("IE")  > -1;
$wasResized = $this->resize > 0;

if ($isMacOs && $isIE && $this->wasInitialized() && $wasResized) {
  // do something
}
```

#### 為何重構
> 讓複雜的 expression 更好理解, 藉由分解成不同片段
1. if () / ?: 
1. 很長的數學運算且是沒有中介部分
1. 很長很多行

#### 有益的地方
> 增加可讀性, 嘗試讓這些變數代表要表示的意思

#### 如何重構
1. 新增新的一列去區隔相對的expression,  定義新的 variable 並且去 assign 複雜的 expression
1. 取代部份的expression 用新的變數
1. 重複上述步驟 

### [Inline Temp](https://sourcemaking.com/refactoring/inline-temp)
使用時機 : 使用到暫存的變數時

#### 問題 
> 你有一個暫時的變數是用來 assign 給 return 而且沒有其他用處

```php
$basePrice = $anOrder->basePrice();
return $basePrice > 1000;
```

#### 解法
> 用它原本的expression 取代變數
```php 
return $anOrder->basePrice() > 1000;
``` 

#### 為何重構
> 區域變數經常是用來當作  Replace Temp with Query 的一部分 或者給 extract method

#### 有益的地方
沒有特殊的益處, 但如果是接受 method 的回傳那可以增加可讀性 

#### 如何重構
> 找出所有使用這個變數的地方. 並且用 expression 取代

### [Replace Temp with Query](https://sourcemaking.com/refactoring/replace-temp-with-query)
使用時機 : 物件內儲存的變數需要互相做運算 

#### 問題
> 某個變數是存一個 expression 的結果
```php
$basePrice = $this->quantity * $this->itemPrice;
if ($basePrice > 1000) {
  return $basePrice * 0.95;
} else {
  return $basePrice * 0.98;
}
```

#### 解法
> 將整個 expression 寫成一個 method 並且回傳結果
```php
if ($this->basePrice() > 1000) {
  return $this->basePrice() * 0.95;
} else {
  return $this->basePrice() * 0.98;
}

...

function basePrice() {
  return $this->quantity * $this->itemPrice;
}
```

#### 為何重構
> 因為這個 method 可能會在別的地方被發現. 所以寫在一個地方比較好共用

#### 有益的地方
1. 可讀性. getTax() 比 orderPrice() * 0.2 還好讀懂
1. 同樣的 code 是不好的

#### 如何重構
1. 確定這個值是只有被assign 給變數一次, 使用  Split Temporary Variable 確定變數只有被使用來存取 expression 的結果
1. 使用  Extract Method  去將 expression 放在一個新 method 裡. 確保這個 method 只有回傳值並且沒有改變 object 的 state
1. 用新 method 取代變數

### [Split Temporary Variable](https://sourcemaking.com/refactoring/split-temporary-variable)
使用時機 : 使用同一個暫存變數存取不同種類的值


#### 問題
> 你有一個區域變數是被用來暫時儲存值
```php
$temp = 2 * ($this->height + $this->width);
echo $temp;
$temp = $this->height * $this->width;
echo $temp;
```

#### 解法
> 用不同的變數儲存不同的值. 每個變數應該負責一個值
```php
$perimeter = 2 * ($this->height + $this->width);
echo $perimeter;
$area = $this->height * $this->width;
echo $area;
```

#### 為何重構
> 當你需要改變變數. 你會必須要重複檢查去確保正確的值是被使用的 

#### 有益的地方
1. 程式碼應該只負責一件事情而且只有一件. 這會讓 maintain 更簡單
1. 增加可讀性

#### 如何重構
1. 找出變數名稱並且給予它正確的名稱(跟數值相關的名稱)
1. 用新名字取代
1. 重複上述步驟直到每個值都有它特殊的變數名

### [Remove Assignments to Parameters](https://sourcemaking.com/refactoring/remove-assignments-to-parameters)
使用時機 : 方法輸入的變數值會發生改變時 

#### 問題
直接用傳進來的參數
```php
function discount($inputVal, $quantity) {
  if ($inputVal > 50) {
    $inputVal -= 2;
  }
...
}
```

#### 解法
給傳進來的參數一個變數
```php
function discount($inputVal, $quantity) {
  $result = $inputVal;
  if ($inputVal > 50) {
    $result -= 2;
  }
  ...
```


#### 為何重構
1. 假設傳進來的是 reference, 那麼當參數值一改變在外面的也會變
2. 當一個變數被很多次的 assign 那麼繼很難知道這個變數是在儲存甚麼值

#### 有益的地方
1. 程式中的每個 element 應該就只負責一件事情

#### 如何重構
1. 建立一個 local variable, 然後 assign 你的parameter 變數值給區域變數
1. 所有的方法都用這種方式, 去改變 

### [Replace Method with Method Object](https://sourcemaking.com/refactoring/replace-method-with-method-object)
使用時機 : 一個物件裡面有太多區域變數


#### 問題
你有一個很長的 method 裡面包含了很多變數

```php
class Order {
  // ...
  public function price() {
    $primaryBasePrice = 10;
    $secondaryBasePrice = 20;
    $tertiaryBasePrice = 30;
    // Perform long computation.
  }
}
```

#### 解法
將這個方法裡的變數, 變成一個 class 的 property, 竟且將相關的方法包進這個 class 裡
```php
class Order {
  // ...
  public function price() {
    return (new PriceCalculator($this))->compute();
  }
}

class PriceCalculator {
  private $primaryBasePrice;
  private $secondaryBasePrice;
  private $tertiaryBasePrice;
  
  public function __construct(Order $order) {
      // Copy relevant information from the
      // order object.
  }
  
  public function compute() {
    // Perform long computation.
  }
}
```


#### 為何重構
一個過長的 method 且你無法分割因為眾多的區域變數

#### 有益的地方
分離一個過長的方法是避免方法過大的手段

#### 如何重構
1. 建立新的 class, 根據那些變數去命名 class
1. 在新的 class 建立 private field, 給每個 local variable
1. 建立 constructor, 去初始化 private field 值
1.  宣告主要的方法且複製原始的方法 code 且用 private filed 去替換
1. 將原本 class 中的方法用已建立新物件去拿值

### [Substitute Algorithm](https://sourcemaking.com/refactoring/substitute-algorithm)
使用時機 : 當 method 可以用比較少行程式碼寫成同樣效果時

#### 問題
想要用新的演算法
```php
function foundPerson(array $people){
  for ($i = 0; $i < count($people); $i++) {
    if ($people[$i] === "Don") {
      return "Don";
    }
    if ($people[$i] === "John") {
      return "John";
    }
    if ($people[$i] === "Kent") {
      return "Kent";
    }
  }
  return "";
}
```
#### 解法
修改 method 的 body 且結果是和之前的寫的方法一樣
```php
function foundPerson(array $people){
  foreach (["Don", "John", "Kent"] as $needle) {
    $id = array_search($needle, $people, true);
    if ($id !== false) {
      return $people[$id];
    }
  }
  return "";
}
```

#### 為何重構
1. 隨著時間的演進, method 可能變成不適合的
1. 需求可能改變

#### 如何重構
1. 確定你有簡化方法
1. 將舊的寫法改寫並且測試
1. 假設結果不符合舊的寫法, 那就先復原看看差距在哪
1. 假設所有的測試都通過那就刪除舊的換新的

# 簡化條件描述式 - Simplifying Conditional Expressions
### [Decompose Conditional](https://sourcemaking.com/refactoring/decompose-conditional)
使用時機 :  條件描述的太複雜時, 用 method 包裝

#### 問題
#### 解法
#### 為何重構
#### 有益的地方
#### 如何重構

### [Consolidate Conditional Expression](https://sourcemaking.com/refactoring/consolidate-conditional-expression)
使用時機 : method 結果相同時, 將各個條件包裝成一個 method

#### 問題
#### 解法
#### 為何重構
#### 有益的地方
#### 如何重構

### [Consolidate Duplicate Conditional Fragments](https://sourcemaking.com/refactoring/consolidate-duplicate-conditional-fragments)
使用時機 : 在多個條件判斷式中有呼叫相同的 method時

#### 問題
#### 解法
#### 為何重構
#### 有益的地方
#### 如何重構

### [Remove Control Flag](https://sourcemaking.com/refactoring/remove-control-flag)
使用時機 : 當有一個 control flag 對很多 boolean 表示式時

#### 問題
#### 解法
#### 為何重構
#### 有益的地方
#### 如何重構

### [Replace Nested Conditional with Guard Clauses](https://sourcemaking.com/refactoring/replace-nested-conditional-with-guard-clauses)
使用時機 : 巢狀迴圈太過多層且必須要回傳數值時

#### 問題
#### 解法
#### 為何重構
#### 有益的地方
#### 如何重構

### [Replace Conditional with Polymorphism](https://sourcemaking.com/refactoring/replace-conditional-with-polymorphism)
使用時機 : 當有條件式必須要根據物件型態時

#### 問題
#### 解法
#### 為何重構
#### 有益的地方
#### 如何重構

### [Introduce Null Object](https://sourcemaking.com/refactoring/introduce-null-object)
使用時機 : 當method 回傳 null 而非 real object

#### 問題
#### 解法
#### 為何重構
#### 有益的地方
#### 如何重構

# 簡化函式呼叫 - Simplifying Method Calls
### [Rename Method](https://sourcemaking.com/refactoring/rename-method)
使用時機 : 當 method name 沒有表示出它要做的事情時

#### 問題
#### 解法
#### 為何重構
#### 有益的地方
#### 如何重構

### [Add Parameter](https://sourcemaking.com/refactoring/add-parameter)
使用時機 : 當 method 沒有足夠的資料去表現出它要做的事情時

#### 問題
#### 解法
#### 為何重構
#### 有益的地方
#### 如何重構

### [Remove Parameter](https://sourcemaking.com/refactoring/remove-parameter)
使用時機 :當 method 沒有用到這個變數時

#### 問題
#### 解法
#### 為何重構
#### 有益的地方
#### 如何重構

### [Separate Query from Modifier](https://sourcemaking.com/refactoring/separate-query-from-modifier)
使用時機 : 當 method 做兩件事情以上時

#### 問題
#### 解法
#### 為何重構
#### 有益的地方
#### 如何重構

### [Parameterize Method](https://sourcemaking.com/refactoring/parameterize-method)
使用時機 : 多個 method 做類似的事情 

#### 問題
#### 解法
#### 為何重構
#### 有益的地方
#### 如何重構

### [Replace Parameter with Explicit Methods](https://sourcemaking.com/refactoring/replace-parameter-with-explicit-methods)
使用時機 : 根據特定變數做不同的事情

#### 問題
#### 解法
#### 為何重構
#### 有益的地方
#### 如何重構

### [Preserve Whole Object](https://sourcemaking.com/refactoring/preserve-whole-object)
使用時機 : 將多個object 的 property 傳入method

#### 問題
#### 解法
#### 為何重構
#### 有益的地方
#### 如何重構

### [Replace Parameter with Method Call](https://sourcemaking.com/refactoring/replace-parameter-with-method-call)
使用時機 : 太多變數要傳入一個 method 中時

#### 問題
#### 解法
#### 為何重構
#### 有益的地方
#### 如何重構

### [Introduce Parameter Object](https://sourcemaking.com/refactoring/introduce-parameter-object)
使用時機 : 很多 method 會用到同一組參數

#### 問題
#### 解法
#### 為何重構
#### 有益的地方
#### 如何重構

### [Remove Setting Method](https://sourcemaking.com/refactoring/remove-setting-method)
使用時機 : 當有 setMethod 時

#### 問題
#### 解法
#### 為何重構
#### 有益的地方
#### 如何重構

### [Hide Method](https://sourcemaking.com/refactoring/hide-method)
使用時機 : 沒有被其它 class 用到時

#### 問題
#### 解法
#### 為何重構
#### 有益的地方
#### 如何重構

### [Replace Constructor with Factory Method](https://sourcemaking.com/refactoring/replace-constructor-with-factory-method)
使用時機: 複雜的 constructor 

#### 問題
#### 解法
#### 為何重構
#### 有益的地方
#### 如何重構

### [Replace Error Code with Exception](https://sourcemaking.com/refactoring/replace-error-code-with-exception)
使用時機: 當有錯誤發生時, 不要 return 而是丟出錯誤

#### 問題
#### 解法
#### 為何重構
#### 有益的地方
#### 如何重構