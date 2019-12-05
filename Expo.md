[expo 安裝流程](https://expo.io/learn)  
[教學文章](https://ithelp.ithome.com.tw/articles/10190720)  
[與 expo 相關的 react native](https://docs.expo.io/versions/v31.0.0/react-native/tutorial)

```
//commandline
cd my-new-project
expo start
```

# 問題
> [無法啟動 app](https://github.com/expo/expo/issues/511)  
> Couldn't adb reverse: Invalid source port: 'null' - When connecting phone via usb

```
expo start
expo start --lan
expo start -c // 清除 cache
```

> _react["default"].memo is not a function. (In '_react["defaults"].memo(connectFunction)', '_react["defaults"].memo' is undefined.

```
解法:降版本
yarn install react-redux@6.0.1
expo r -c // 清 cache

```

> 要在 android 上跑
用 expo tunnel 

```
expo p  // push 到 expo 上
```