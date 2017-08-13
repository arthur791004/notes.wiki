# HTTP Cache

## HTTP Status
- 200: Cache 期間內不會發出 request，且 response 為 200
- 304: Cache 已過期，但 ETag 並沒有更新，所以可以繼續使用

## Strategy
- Cache Only
- Cache First
- Network Only
- Network First
- Fastest

## Libary
- sw-toolbox
- sw-precache
- Workbox (sw-toolbox + sw-precache)
  - 可以透過 cli 或是整合 webpack 等自動生成
  - workboxPlugin 

# First Render
- Blocked Rednering
- Render Priority
  - Highest: 如 HTML、CSS 
  - High: 如 JS*
  - Medium: 如 Favicon
  - Low: 如圖片
  - Lowest: 如 prefetch 的資源
- 如何降低 Redner Priority
  - css
    ```
    // 一般： media="print"
    <link media="print" href="print.css" rel="stylesheet">
    // IE 相關： media="(-ms-high-contrast: active), (-ms-high-contrast: none)"
    <link
      rel="stylesheet" href="css/ie.css"
      media="(-ms-high-contrast: active), (-ms-high-contrast: none)">
    ```
  - js
    - async, defer: render priority 都會降至 Low，但現實中其實不常用...
      - async: 載完後就會馬上執行 
      - defer: 等 DOM parse 完才會執行
- Code Splitting
  ```
  import('fatLibrary').then(fatLibrary => {
    console.log(fatLibrary)
  });
  ```
- Precache
  ```
  // 通常透過 tool 自動生成
  importScripts('workbox-sw.js');
  
  const workboxSW = new WorkboxSW();
  
  workboxSW.precache([{
    url: '/dist/2.js',
    revision: '4301192...d3c2cb'
  }]);
  ```

# HTTP/2

# Others
- preload
- prefetch
- IndexedDB
- HTTP/2
- Server Push
- SSR

# Reference
- [React Stack 開發體驗與優化策略](https://medium.com/@evenchange4/react-stack-%E9%96%8B%E7%99%BC%E9%AB%94%E9%A9%97%E8%88%87%E5%84%AA%E5%8C%96%E7%AD%96%E7%95%A5-b056da2fa0aa)
- [Twitter Lite and High Performance React Progressive Web Apps at Scale](https://medium.com/@paularmstrong/twitter-lite-and-high-performance-react-progressive-web-apps-at-scale-d28a00e780a3)
- [Progressive Web Apps with React.js: Part 2 — Page Load Performance](https://medium.com/@addyosmani/progressive-web-apps-with-react-js-part-2-page-load-performance-33b932d97cf2)
- [Progressive loading for modern web applications via code splitting](https://blog.lavrton.com/progressive-loading-for-modern-web-applications-via-code-splitting-fb43999735c6)
- [The cost of small modules](https://nolanlawson.com/2016/08/15/the-cost-of-small-modules/)
- [Automatic Code Splitting for React Router w/ ES6 Imports](https://medium.com/modus-create-front-end-development/automatic-code-splitting-for-react-router-w-es6-imports-a0abdaa491e9)
- [前端性能優化與 SEO](https://medium.com/@Negaihoshi/%E5%89%8D%E7%AB%AF%E6%80%A7%E8%83%BD%E5%84%AA%E5%8C%96%E8%88%87-seo-e7173108088f)
- [Preload, Prefetch And Priorities in Chrome](https://medium.com/reloading/preload-prefetch-and-priorities-in-chrome-776165961bbf)
- [[译]Preload，Prefetch 和它们在 Chrome 之中的优先级](https://juejin.im/post/58e8acf10ce46300585a7a42)
- [Two Quick Ways To Reduce React App’s Size In Production](https://medium.com/@rajaraodv/two-quick-ways-to-reduce-react-apps-size-in-production-82226605771a)
- [React is Slow, React is Fast: Optimizing React Apps in Practice](https://medium.com/dailyjs/react-is-slow-react-is-fast-optimizing-react-apps-in-practice-394176a11fba)
- [Webpack 3 + React — Production build tips](https://medium.com/netscape/webpack-3-react-production-build-tips-d20507dba99a)