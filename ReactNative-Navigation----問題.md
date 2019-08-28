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
```javascript                   
navigation props 會自動被注入給所有 screen components

this.props.navigation

.navigate('RouteName') - 推入一個新的 route 到 stack(如果沒有的話)(存在於 stack route 會跳到那頁)
.navigate('RouteName', { A : 'value'} ) - 丟參數給route
.getParam(paramName, defaultValue) - 取得從 navigation 而來的參數
.state.params - 這會是 null 假如沒有參數傳過來

.push('RouteName') - 會一直推入 route
navigation.push(routeName, params, action)

.goBack() - 會到上一個畫面 
navigation.goBack(SCREEN_KEY_B) // will go to screen A FROM screen B 

.popToTop() - 可以回到在 stack 裡的第一個screen

.pop() - 回到 stack
navigation.pop(n)

.replace() - 取代現在的 route
navigation.replace(routeName, params, action)

.dismiss() -  dismiss the current stack

.reset() -  wipe the navigator state and replace it with the result of several actions

```
[reset/replace/push/pop/popTop 參數](https://reactnavigation.org/docs/en/stack-actions.html)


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

# 在  navigate 的時候會將 stack 裡的所有 screen 全跑過所以會觸發 componentDidMount ...

# [createBottomTabNavigator 不知道為什麼選擇選項時會掛掉](https://github.com/react-navigation/react-navigation/issues/2201#issuecomment-393554925)
```
解法是清掉所有 console.log()
```