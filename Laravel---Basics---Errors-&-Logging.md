# 產生 exception 
> php artisan make:exception CardCreatedException


# 處理 exception 

```php 
//controller 
use App\Exceptions\CardCreateException;
try {
    //...create card sql  
} catch(\Exception $exception) {
      throw new CardCreatedException('新增卡片失敗');
}

// handler
use App\Exceptions\CardCreateException;
use Illuminate\Validation\ValidationException;
use Illuminate\Database\Eloquent\ModelNotFoundException;

public function report(Exception $exception)
{
    if ($exception instanceof CardCreateException) {
        // log
    }  elseif ($exception instanceof ValidationException) {
       // log validation 相關
    } elseif ($exception instanceof ModelNotFoundException) {
        // log validation 相關
    }
  

    parent::report($exception);
}


```