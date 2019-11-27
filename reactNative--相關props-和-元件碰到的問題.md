# [react-native-drawer](https://github.com/root-two/react-native-drawer)

```
type="displace" //有佔 view 的比例 
type="overlay" //直接浮在最上層
type='static' //固定在上面

acceptPan={true} // 可不可以拖拉
panThreshold={0.2} // 拖拉的螢幕比例去開或關
captureGestures={true} // 辨識在pan mask 裡面
closedDrawerOffset={-3} // 定義 drawer 關閉的時候 drawer 會出現多少
openDrawerOffset={0.2} // 打開 drawer 後 main 剩下的比率
styles = {{
  drawer,
  main, // 被 drawer 包住的 style
  drawerOverlay, // drawer 打開時的 style
  mainOverlay // 覆蓋在 main 上的 style
}}

side = 'left' // 方向預設是 left
panCloseMask = {0.2} // 開始關閉動畫根據螢幕比率
panOpenMask  = {0.2} // 開始開啟動畫根據螢幕比率
```

# react-native-render-html 
props - html 不可以為空 