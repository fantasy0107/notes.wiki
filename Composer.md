# 參考
[composer 正體中文](https://getcomposer.ycnets.com/doc/03-cli.md#dump-autoload-dumpautoload-)


```
composer config --list --global
```

# command
```
composer dump-autoloadd - 更新 autoloader
composer require vendor/pacakge:version - 安裝套件
composer require --dev vendor/pacakge:version - 安裝套件(在開發環境時) 
composer clearcache - 清 cache
composer remove vendor/package - 移除套件
composer global show -i - 顯示所有 global 安裝的package
composer config --list --global | grep -w home - 顯示 global composer path
```

# 問題
[和同事工作流程 composer 相關](https://stackoverflow.com/questions/17340636/composer-workflow-how-to-update-composer-lock-when-i-changed-a-dependence)