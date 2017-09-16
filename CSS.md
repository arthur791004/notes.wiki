# CSS 的七大問題
- 全域命名空間：例如 bootstrap 就有超過 600 個 class
- 依賴關係：CSS 本身無法模組化，並宣告依賴關係
- 不必要的程式碼：已經用不到的 CSS style 常常殘留在程式碼中
- class 最小化：把很長的 class 壓縮成比較短的 class 才能節省檔案大小
- 共享常數：JavaScript 與 CSS 之間常會需要用到同一個常數
- 無決定性的解析方式：CSS 規則抵觸時的優先權判斷很容易造成 bug
- 破壞隔離性：可以藉由 selector 直接調整內部元素的 style

# Variety CSS
- Pure
- Inline Style
- Sass
- Less
- Stylus
- PostCSS
- CSS Modules
- Styled-components

# Common CSS Problems
- [垂直置中的七種方式](http://www.oxxostudio.tw/articles/201502/css-vertical-align-7methods.html)

# Flexbox
- [A Complete Guide to Flexbox](https://css-tricks.com/snippets/css/a-guide-to-flexbox/)
- [FLEXBOX FROGGY](http://flexboxfroggy.com/)

# Reference
- [CSS-Tricks](https://css-tricks.com/)
- [Can I Use](http://caniuse.com/#feat=flexbox)
- [CSS Evolution: From CSS, SASS, BEM, CSS Modules to Styled Components](https://m.alphasights.com/css-evolution-from-css-sass-bem-css-modules-to-styled-components-d4c1da3a659b?gi=effc4d766bad)
- [Methods to Organize CSS](https://css-tricks.com/methods-organize-css/?utm_source=dlvr.it&utm_medium=facebook)
- [CSS in JS](https://speakerdeck.com/vjeux/react-css-in-js)
- [styled-components](https://github.com/styled-components/styled-components)
- [react 项目中的css处理](http://echizen.github.io/tech/2017/03-09-css-in-react)
- [深入解析 CSS Flexbox](http://www.oxxostudio.tw/articles/201501/css-flexbox.html)
- [CSS 偽元素 ( before 與 after )](http://www.oxxostudio.tw/articles/201706/pseudo-element-1.html)
- [30 天 CSS 隨手筆記](http://ithelp.ithome.com.tw/users/20103812/ironman/1213)
- [善用 CSS 中的 table-layout 屬性加快 Table 的顯示速度](https://blog.miniasp.com/post/2009/04/20/Use-CSS-table-layout-property-to-speed-up-table-rendering.aspx)
- [CSS Modules 用法教程](http://www.ruanyifeng.com/blog/2016/06/css_modules.html)
- [20 essential CSS tricks every designer should know](https://medium.com/@WebdesignerDepot/20-essential-css-tricks-every-designer-should-know-bccf0ca81b1c)
- [A Unified Styling Language](https://medium.com/seek-blog/a-unified-styling-language-d0c208de2660)
- [Padding Bottom Overflow Not Working](https://stackoverflow.com/questions/20624938/padding-bottom-is-ignored-in-firefox-and-ie-on-overflowing-elements-with-no-cont)
- [详解CSS float属性](http://luopq.com/2015/11/08/CSS-float/)

# Note
- box-model
  - box-sizing
- float, clear, clearfix
  - float: 讓元素向左或向右浮動
  - clear: 清除 float 效果，但本身無意義又會佔空間
  - clearfix
    - 同 clear，但本身不會佔空間 (透過 before, after 實作)
    - 解決 float 會造成父元素塌陷的問題
- position
  - static
  - relative
  - absolute
  - fixed