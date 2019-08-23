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


