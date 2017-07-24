# Coding Style
- [airbnb](https://github.com/airbnb/javascript)
- [17 media](https://www.npmjs.com/package/@17media/eslint-config-17media)

# Webpack 3 
- eslint
- loader
- dynamic import
- [code splitting](https://webpack.github.io/docs/code-splitting.html)
- optimization
- HMR (Hot Module Replacement)
- [High CPU](https://github.com/webpack/webpack/issues/1706#issuecomment-280060069)

# Frontend
## Javascript
### Basic
- native
- scope
- this
- prototype
- inherit / extend
- Promise
- async & await
- Regular Expression
  - lookahead/lookbehind
- Polyfill
- Date format
- Error handling
- Log

### Library
- react
  - key & context
- redux
  - [redux-observable](https://github.com/redux-observable/redux-observable)
  - [redux-immutable](https://github.com/gajus/redux-immutable)
- [reselect](https://github.com/reactjs/reselect)
- lazy loading
  - [react-loadable](https://github.com/thejameskyle/react-loadable)
- router
  - [react-router v4](https://reacttraining.com/react-router/)
- i18n
  - [react-intl](https://github.com/yahoo/react-intl)
- type
  - [flow](https://flow.org/)
  - typescript
- CSS
  - [css modules](https://github.com/css-modules/css-modules)
  - [styled-components v2](https://github.com/styled-components/styled-components)
- API
  - axios
  - Observable.ajax
  - request
  - fetch
  - superagent
- Form
  - redux-form
- UI
  - Storybook
- Reactive
  - [Rxjs](https://github.com/Reactive-Extensions/RxJS)
- Immutable
  - [Immutable.js](https://facebook.github.io/immutable-js/)
- Dynamic Header
  - [react-helmet](https://github.com/nfl/react-helmet)
- Others
  - lodash
  - d3.js
  - video.js
  - husky

## Performance
- Preload & Prefetch
- Pre-cache
- async & defer
- CDN
- SSR
- Lazy Loading
- Compression
  - Minify javascript, css
  - JS
    - [Facebook Prepack](https://github.com/facebook/prepack)
    - [Google closure-compiler-js](https://github.com/google/closure-compiler-js)
  - Image
    - jpg, png, webp, sprites
- Service worker
- HTTP/2
- HTTP Cache
- HTTP Compression

## CSS
- CSS3
- Sass
- [before/after](http://www.oxxostudio.tw/articles/201706/pseudo-element-1.html)
- selector
- flexbox
- grid
- units: px, em, rem, vw, vh, vmax, vmin
- animation
  - keyframe
  - timing function
- performance
  - opacity

## HTML
- HTML5
- Open Graph Protocol
- viewport

## Browser
- CORS
- Storage
  - cookie
  - localStorage/sessionStorage

# Image
- svg
- png
- png sprite
- webp

## Security
- XSS
- CSRF

## UI
- Material
- Boostrap4
- RWD
- Skeleton Screen
- Infinite scroll
- Feedback
  - Empty State, Loading, Error, ...etc

# Backend
## Node
- Web Server
  - Express
  - Koa2
- Routing
- API
  - Restful
  - GraphQL
- Authentication
  - passport
    - local
    - social: Facebook, Google, Twitter, Github, LinkedIn, AD
  - Token-Based
    - JWT (JSON Web Tokens)
  - encrypt
    - bcrypt
- Permission
  - auth
  - role
- Error Handling
- I/O
  - file
  - stream
  - upload file
    - library: multer
    - format: json, form, multi-part
- Cache
- Others
  - pagination
  - websocket
  - pubnub

## Go
- todo...

## Database
- Mongo
- MySQL
- Redis

# Git
- workflow
- general commands
- pre-commit
- post-commit

# Testing
- [jest](https://facebook.github.io/jest/)
  - [jest-styled-components](https://github.com/styled-components/jest-styled-components)
- [enzyme](https://github.com/airbnb/enzyme)

# Docker

# CI/CD
- CircleCI
- Jenkins

# Deploy
- GCP
- AWS
- Heroku

# Reference
- [前端性能優化與 SEO](https://medium.com/@Negaihoshi/%E5%89%8D%E7%AB%AF%E6%80%A7%E8%83%BD%E5%84%AA%E5%8C%96%E8%88%87-seo-e7173108088f)
- [饿了么的 PWA 升级实践](https://huangxuan.me/2017/07/12/upgrading-eleme-to-pwa/)
- [[译]Preload，Prefetch 和它们在 Chrome 之中的优先级](https://juejin.im/post/58e8acf10ce46300585a7a42)
- [CSS Evolution: From CSS, SASS, BEM, CSS Modules to Styled Components](https://m.alphasights.com/css-evolution-from-css-sass-bem-css-modules-to-styled-components-d4c1da3a659b)
- [Methods to Organize CSS](https://css-tricks.com/methods-organize-css/?utm_source=dlvr.it&utm_medium=facebook)
- [30 天精通 RxJS](http://ithelp.ithome.com.tw/articles/10186104)