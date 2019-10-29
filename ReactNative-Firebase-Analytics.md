# 安裝

[firebase app](https://invertase.io/oss/react-native-firebase/v6/app/quick-start)  
[firebase app android](https://invertase.io/oss/react-native-firebase/v6/app/android)   
[firebase analytic](https://invertase.io/oss/react-native-firebase/v6/analytics/quick-start)    
[firebase analytics android](https://invertase.io/oss/react-native-firebase/v6/analytics/android)    

> 照著步驟安裝完後不用設定什麼 firebase.initializeApp 等等的就可以使用

# 問題
> A problem occurred evaluating project ':@react-native-firebase_analytics'.
> Could not find method platform() for arguments [com.google.firebase:firebase-bom:21.1.0] on object of type org.gradle.api.internal.artifacts.dsl.dependencies.DefaultDependencyHandler.


[github](https://stackoverflow.com/questions/57329362/error-could-not-find-method-platform-for-arguments-react-native-firebase)      
[解法](https://isprometheo.github.io/2019/08/22/React-Native-%EB%B9%8C%EB%93%9C-%EC%8B%A4%ED%8C%A8-%ED%95%B4%EA%B2%B0(Firebase-Analytics).html)

[Debug View](https://support.google.com/firebase/answer/7201382?hl=zh-Hans&utm_id=ad)
開啟 debug view
```
adb shell setprop debug.firebase.analytics.app <package_name>
```
關閉 debug view 
```
adb shell setprop debug.firebase.analytics.app .none.
```

[文件](https://firebase.google.com/docs/analytics/events?platform=android)
>  If your app needs to collect additional data, you can log up to 500 different Analytics Event types in your app.    
> event names are case-sensitive 

[查詢事件特定 event](https://stackoverflow.com/questions/40482478/how-to-add-firebase-custom-events-for-analytics)
> Firebase Analytics -> Stream View -> Select Events -> Top events -> select_content

# 其它
1. 當天的紀錄明天才會有

# 定價 
> 目前是免費
[官方](https://firebase.google.com/pricing/?hl=zh-en)



# 參考資料
[官方文件](https://firebase.google.com/docs/analytics)