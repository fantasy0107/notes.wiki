# 基本概念
[State - 元件內部可以使用的變數](https://facebook.github.io/react-native/docs/state)  
[Props - component property 可以在元件內部被拿來使用](https://facebook.github.io/react-native/docs/props)  
[Style - 像 css](https://facebook.github.io/react-native/docs/style)   
[StyleSheet - 統一管理 css](https://facebook.github.io/react-native/docs/stylesheet)  
```
1. 分離 UI
2. 樣式命名管理
3. 重用
4. 使用樣式表的 ID 來引用樣式 而不是每次產生新的 object 
```

[Layout Props](https://facebook.github.io/react-native/docs/layout-props)  
[FlexBox](https://facebook.github.io/react-native/docs/flexbox)

可以用array map 去印出view
```
 { 
    SampleNameArray.map((item, key)=>(
         <Text key={key} style={styles.TextStyle} onPress={ this.SampleFunction.bind(this, item) }> { item } </Text>)
    )
}
```

[ref 使用](https://stackoverflow.com/questions/43936486/react-native-flatlist-get-refs-to-scroll)
```
// ref props 可以指定 component 
<TextInput
    ref={input => this.textInput = input}
    onSubmitEditing={this.onSubmitEditing.bind(this)
/>

使用 component 提供的 Methods
focus() {
    this.textInput.focus()
}
```

#  components
## react native
1. [Text 文字](https://facebook.github.io/react-native/docs/text)  
[字形](https://github.com/react-native-training/react-native-fonts)


color - #e4e4e499 = #e4e4e4 (顏色) + 99 (透明度)  
[透明度百分比 16進位](https://blog.csdn.net/ouyang_peng/article/details/51896521)

2. [FlatList 列表](https://facebook.github.io/react-native/docs/flatlist)

```
data - 要顯示的資料 (array)
ListHeaderComponent - 在最前面增加 component
ListFooterComponent - 在最尾巴增加 component
onEndReached - 當到底部會執行的動作
onEndReachedThreshold - 多遠算到底部
onViewableItemsChanged - 當看到的畫面產生改變 (要搭配 viewabilityConfig props)
horizontal - 是否要用讓 item 用水平方式呈現? 
```

> 在 flatList 外用scrollView 包會一直觸發 onEnd

[當看到的item發生改變 - props - onViewableItemsChanged](https://stackoverflow.com/questions/45868284/how-to-get-currently-visible-index-in-rn-flat-list)  
[ReactNative之FlatList之onViewableItemsChanged深度挖掘与研究](https://juejin.im/entry/5b72edc16fb9a0096f29a652)

[FlatList ScrollView Error on any State Change - Invariant Violation: Changing onViewableItemsChanged on the fly is not supported ](https://github.com/facebook/react-native/issues/17408)
```
constructor(props) {
    this.handleViewableItemsChanged =         this.handleViewableItemsChanged.bind(this)
        this.viewabilityConfig = {viewAreaCoveragePercentThreshold: 50}
}

handleViewableItemsChanged(info) {
        console.log(info)
    }
    
<FlatList
onViewableItemsChanged={this.handleViewableItemsChanged}
                    viewabilityConfig={this.viewabilityConfig}
/>
```

[要讓 Flatlist 知道除了 data props 有資料改變的props 是用 extradata](https://github.com/facebook/react-native/issues/14125  )
  
  
```javascript 

<FlatList data={...} extraData={this.state} .../>
```

3. [ScrollView 可滑動 view](https://facebook.github.io/react-native/docs/using-a-scrollview)
4. [TouchableOpacity 可以按的](https://facebook.github.io/react-native/docs/touchableopacity)
5. style props
```
zIndex : 垂直的等級
```

[react native element -  ui components](https://react-native-training.github.io/react-native-elements/docs/0.19.1/getting_started.html)  
[React Navigation - route](https://reactnavigation.org/docs/en/getting-started.html)

6. 動畫 Animated
interpolate () 插值 - 將輸入值轉成輸出值
```
const rotation = this.mode.interpolate({
            inputRange: [0, 1],
            outputRange: ['0deg', '45deg']
        });

搭配 Animated.View
<Animated.View style={{
  transform: [
     {rotate: rotation}
  ]
}}>

Animated.View 相關的 style 會跟 interpolate 的值做連動
```



# 專案架構目錄
1. android - android 原生專案程式碼 
1. ios - ios 原生專案程式碼
1. index.js - 專案的進入點
1. package.ks - 預先載入依賴性

# 開發功能選單
## 模擬器除錯
```
iOS -  cmd + d 
android - cmd + m 
```

## 功能
1. Live Reload -> 有更改自動Reload
1. Hot Reloading -> App不重新載入，直接更新View
1. Start Systrace => 效能分析工具
1. Toggle Inspector => 選擇畫面元件，顯示出該元件的style
1. Show Perf Monitor => 顯示UI效能




# Directory Structure
1. actions - 動作 - api, dispatch
1. componenets - 元件
1. images - 圖檔
1. reducers - redux 用
1. screens - 載入 component 整合成 一個畫面
1. router.js - stack + 畫面一層一層疊上去 + 有順序

# 工具 
1. [reactron](https://github.com/infinitered/reactotron) - 辨識你的 react JS 和 react-native 專案

# 其它
[react-native 線上試玩 ](https://snack.expo.io/)  
[react native 中文文件](https://reactnative.cn/)

# 開發 OS
mac os => ios + android
windows => android

# 提醒
1. 過舊的系統不支援  
	1. android >= 4.1(api 16)
    1. ios >= 8.0
1. 不會原生開發的話, 就必須依賴官方或第三方套件支援
1. android 上目前樣式效果支援程度還差一些

# 問題
## 可能的卡頓狀況
```
圖片太大張 解析度太大 => 解法修正 圖片大小
```


## com.android.ddmlib.InstallException: INSTALL_FAILED_DEXOPT
> 移除 app 重新安裝

```
adb uninstall 'app_name' 

// app_name 在 android -> app -> build.gradle
```

## [跑特定版本的 ios simulator && 列出所有 ios simulator](https://stackoverflow.com/questions/37328942/react-native-change-default-ios-simulator-device) 
```
//跑特定版本的 ios simulator 
react-native run-ios --simulator="iPhone 5s"
react-native run-ios --simulator="iPhone 6"
react-native run-ios --simulator="iPhone 6 Plus"

//列出所有 ios simulator
xcrun simctl list devices
```

## android studio 上的模擬器出現 googl play store
```
Your Virtual Devices 在 play store 的部分必須要有 '圖案'

//新建立
1. create virtual device 
2. 選擇 play store 有圖案的 (ex: Nexus 5X)
3. 選擇 system image -> target 欄位有 google play 字樣的image 
(ex: recommended ore/26/x86/android 8.0(google play) )

```

## [ios 手機搖晃](https://stackoverflow.com/questions/42935947/react-native-shaking-gesture-not-working)

```
xcode 路徑
Product -> Libraries -> React.xodeproj -> React -> Base -> RCTDefines.h
Adding RCT_DEV=0 to the preprocessor macros did fix the shaking gesture.
```

## React native 特定平台客製化 - 特定平台檔案命名
```
component.ios.js
component.android.js

//使用方式 - 不指定副檔名 - 這樣會去自動載入該平台(ios/android)檔案
import component from './component'
```

## [google play 上架 64 bit 問題](https://github.com/facebook/react-native/issues/2814)

>  此版本不符合 Google Play 的 64 位元版本規定   
>  下列適用於 64 位元裝置的 APK 或應用程式套件只有 32 位元的原生程式碼：2019050701。  
>  自 2019年8月1日起，所有版本都必須符合 Google Play 的 64 位元版本規定。  

```
android -> app -> build.gradle -> 

defaultConfig {
   ndk {
       abiFilters "armeabi-v7a", "x86" ,"x86_64" //加這個
   }
}
```

# android

要可以跑 File ->  sync project with gradle file
path : View -> tool windows -> profiler

追蹤 leak => Android Studio Profiler
![Android Studio Profiler](https://cdn-images-1.medium.com/max/1600/1*yiVrmGb4j6asCxxzoXchtw.png)




# ios
https://medium.freecodecamp.org/finding-memory-leaks-react-native-app-ios-46e6eeb50c8c

## 追蹤 leak
```
XCode → Product → Profile (⌘ + i)
按下紅點開始追蹤
```
![Alt text](https://cdn-images-1.medium.com/max/1600/1*GBXGQzsr6UMzKiJ0vG29IQ.png)


## 常見的導致 memory leak 問題
https://blog.swmansion.com/hunting-js-memory-leaks-in-react-native-apps-bd73807d0fde

1. Unreleased timers/listeners added in componentDidMount  
> 解法: compnentWillUnmount 釋放


2. Closure scope leaks

## 使用 FormData 時必須要用自己的 物件格式 

[stackoverflow 解法](https://stackoverflow.com/questions/44838357/react-native-send-multipart-form-data-through-http)     
[FormData 原始碼](https://github.com/facebook/react-native/blob/v0.46.0/Libraries/Network/FormData.js#L79)
```javascript     

FormData.append(key, value);
當value 是物件時會做額外的處理 必須要有 uri , type, name 而 數字或文字不會

var example = {
    uri: uriFromCameraRoll,
    type: 'image/jpeg',
    name: 'photo.jpg',
};

所以當要處理自己的物件時 先轉成 json string 在後端轉回來再做處理

傳多個檔案陣列要以 file[] 為key且為結尾 的名稱 ex: 
FormData.append('file[]', example); // 標準
FormData.append('xxxxxfile[]', example); //自定義
```

## support / androidx
[Android Material and appcompat Manifest merger failed
](https://stackoverflow.com/questions/51793345/android-material-and-appcompat-manifest-merger-failed)  
[Androidx和Android support库共存问题解决](https://www.jianshu.com/p/f7a7a8765294)

# [在 parent component 呼叫 child component method](https://github.com/kriasoft/react-starter-kit/issues/909#issuecomment-252969542)
```javascript  
/* Child.js */
import React from 'react'
import withStyles from 'isomorphic-style-loader/lib/withStyles'
import s from './Child.css'

class Child extends React.Component {
  componentDidMount() {
    this.props.onRef(this)
  }
  componentWillUnmount() {
    this.props.onRef(undefined)
  }
  method() {
    window.alert('do stuff')
  }
  render() {
    return <h1 className={s.root}>Hello World!</h1>
  }
}

export default withStyles(s)(Child);
/* Parent.js */
import React from 'react'
import Child from './Child'

class Parent extends React.Component {
  onClick = () => {
    this.child.method() // do stuff
  }
  render() {
    return (
      <div>
        <Child onRef={ref => (this.child = ref)} />
        <button onClick={this.onClick}>Child.method()</button>
      </div>
    );
  }
}
```
