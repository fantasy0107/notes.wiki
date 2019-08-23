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


