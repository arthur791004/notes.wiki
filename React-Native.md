# Component
## Basic
- View: 相當於 `div`
- Text: 相當於 `p`
- [Image](https://facebook.github.io/react-native/docs/images.html)
- Touchables*
  - 可以結合各種的手勢，長按一個按鈕、滾動 List、放大縮小地圖、Swipe 等等
  - `onPress`、`onPressIn`、`onPressOut`、`onLongPress` 等等的 Event Handler
  - Components (被 Touch 之後會有不同的 Feedback)
    - TouchableHighlight: 被 Touch 之後會有一個 Highlight 的效果，可以透過 `underlayColor` 改變
    - TouchableOpacity
    - TouchableNativeFeedback (Only for Android, not recommend)
    - TouchableWithoutFeedback
- Button
  - 只保留了 `onPress`，沒有 `onPressIn`、`onLongPress` 等等的其他 Handler
  - 只保留了 color (在 iOS 是文字顏色、在 Android 是背景顏色) 的客製化，無法設定其他 style
- ScrollView
  - 內容超出一個畫面所能顯示的量時，我們通常需要使用 `ScrollView`，讓它能藉由往下滑來瀏覽
- ListView
  - 用在呈現大量陣列資料時使用，不會一次 Render 所有的 Item，只會 Render 呈現在畫面上的 Item
  - 需要傳遞一個 Function 給 `renderRow`，讓 `ListView` 知道怎麼去 Render 每一列
  - `dataSource` Prop 接一個 `ListView.DataSource`，而產生它的時候要給一個回傳 Boolean 值的 `rowHasChanged` Function，讓它可以判斷兩個 Row 是不是一樣的
  - Example
    ```
    const ds = new ListView.DataSource({
      rowHasChanged: (r1, r2) => r1 !== r2,
    });
    const dataSource = ds.cloneWithRows([
      '1',
      '2',
    ]);
    const renderRow = text => <Text>{text}</Text>

    // usage
    <ListView
      dataSource={dataSource}
      renderRow={renderRow}
    />
    ```

# Style
## StyleSheet.create

## Flexbox Layout

# Cross Platform
## UI
- iOS 上 Title 通常置中，而 Android 上置左
- iOS Tab 使用框線加圓角，Android 使用下底線
- Android 有回上頁的實體按鈕，而 iOS 只有 Home 鍵，所以通常左上角會放回上一頁的按鈕。
- iOS 上方只能左右各放一個按鈕，而 Android 可以放兩個以上的按鈕。
- 確認、取消的按鈕位置的不同

## File Extension
```
<filename>(.android|.ios)?.ext
```

## [Platform Module](https://facebook.github.io/react-native/docs/platform-specific-code.html#platform-module)
```
import { Platform } from 'react-native';

console.log(Platform.OS)
```
## Platform StyleSheet
```
const styles = F8StyleSheet.create({
  container: {
    ios: {
      paddingBottom: 6,
      justifyContent: 'center',
      alignItems: 'center',
    },
    android: {
      paddingLeft: 60,
    },
  },
  // ..
};
```
## Native Modules

# TroubleShooting
- [Why Not Automatically Size Everything? ](https://facebook.github.io/react-native/docs/images.html#why-not-automatically-size-everything)

# Reference
- [React Native Playground](https://rnplay.org/)
- [React Native Playground App](https://itunes.apple.com/us/app/react-native-playground/id1002032944)
- [React Native Styling Cheat Sheet](https://github.com/vhpoet/react-native-styling-cheat-sheet)
- [Introducing Button, Faster Installs with Yarn, and a Public Roadmap](https://facebook.github.io/react-native/blog/2016/11/08/introducing-button-yarn-and-a-public-roadmap.html)
- [React Native 30 days](http://ithelp.ithome.com.tw/users/20103630/articles?page=2)
- Cross Platform Design
  - [Building the F8 2016 App: Part 2 - Designing an App for Multiple Platforms](http://makeitopen.com/tutorials/building-the-f8-app/design/)
  - [iOS Human Interface Guidelines](https://developer.apple.com/ios/human-interface-guidelines/overview/design-principles/)
  - [Android Material Design](https://developer.android.com/design/index.html)