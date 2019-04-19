[官方文件](https://reactnavigation.org/)
> react native route

# 建立 route
## Creating a stack navigator
> createStackNavigator - 回傳 react component 的 function    
> routeName : ComponentName

```
const RootStack = createStackNavigator(
  {
    Home: HomeScreen, //navigate Home 會呼叫 HomeScreen component
    Details: DetailsScreen,
  },
  {
    initialRouteName: 'Home', // 初始化
  }
);
```
[跳多個不同 stack 的解法](https://github.com/react-navigation/react-navigation/issues/697#issuecomment-309359044)

## [在多個 screen 之間移動](https://reactnavigation.org/docs/en/navigating.html)
- this.props.navigation.goBack() - header bar 會自動顯式返回鍵
- navigation props 會自動被注入給所有 screen components 

## [傳遞 parameters 給 route](https://reactnavigation.org/docs/en/params.html)
- this.props.navigation.navigate('RouteName', { /* params go here */ }) - 丟參數給route
- this.props.navigation.getParam(paramName, defaultValue) - 取得從 navigation 而來的參數
- this.props.navigation.state.params - 這會是 null 假如沒有參數傳過來

## [編輯 header bar](https://reactnavigation.org/docs/en/headers.html)
- navigationOptions 

### 使用 parameters 在 title
```
static navigationOptions = ({ navigation }) => {
    return {
      title: navigation.getParam('otherParam', 'A Nested Details Screen'),
    };
  };
```

# 相關 porps
```
this.props.navigation.navigate('RouteName') - 推入一個新的 route 到 stack(如果沒有的話)(存在於 stack route 會跳到那頁)
this.props.navigation.push('RouteName') - 會一直推入 route
this.props.navigation.goBack() - 會到上一個畫面
his.props.navigation.popToTop() => 可以回到在 stack 裡的第一個screen

```

# 問題
## 如果是在不同的 stack 直接跳過去會沒有返回鍵

# 其它
## 安裝
```
yarn add react-navigation
```


## React Navigation 丟參數到 route 
```
//丟參數
this.props.navigation.navigate(
    'RouteName', 
    {
        itemId: 86, 
        otherParam: 'anything you want here',
    }//parameter
);

//取得參數
const { navigation } = this.props;
const itemId = navigation.getParam('itemId', 'NO-ID');
```



[Passing parameters to routes](https://reactnavigation.org/docs/en/params.html)