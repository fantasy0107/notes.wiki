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
#### 解法
#### 為何重構
#### 有益的地方
#### 如何重構

### [Replace Temp with Query](https://sourcemaking.com/refactoring/replace-temp-with-query)
使用時機 : 物件內儲存的變數需要互相做運算 

#### 問題
#### 解法
#### 為何重構
#### 有益的地方
#### 如何重構

### [Split Temporary Variable](https://sourcemaking.com/refactoring/split-temporary-variable)
使用時機 : 使用同一個暫存變數存取不同種類的值

#### 問題
#### 解法
#### 為何重構
#### 有益的地方
#### 如何重構

### [Remove Assignments to Parameters](https://sourcemaking.com/refactoring/remove-assignments-to-parameters)
使用時機 : 方法輸入的變數值會發生改變時 

#### 問題
#### 解法
#### 為何重構
#### 有益的地方
#### 如何重構

### [Replace Method with Method Object](https://sourcemaking.com/refactoring/replace-method-with-method-object)
使用時機 : 一個物件裡面有太多區域變數

#### 問題
#### 解法
#### 為何重構
#### 有益的地方
#### 如何重構

### [Substitute Algorithm](https://sourcemaking.com/refactoring/substitute-algorithm)
使用時機 : 當 method 可以用比較少行程式碼寫成同樣效果時

#### 問題
#### 解法
#### 為何重構
#### 有益的地方
#### 如何重構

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