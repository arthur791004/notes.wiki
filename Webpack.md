# Flow
`file` ---> `loaders` ---> `compile/process`
- Example
  - `*.js` ---> `babel-loader` ---> `babel-core` (compile)

# [Basic](https://webpack.js.org/guides/getting-started/)

# [Configuration](https://webpack.js.org/configuration/)
```js
{
  entry: options.entry,
  output: Object.assign({ // Compile into js/build.js
    path: path.resolve(process.cwd(), 'build'),
    publicPath: '/',
  }, options.output), // Merge with env dependent settings
  module: {
    rules: [{
      test: /\.js$/, // Transform all .js files required somewhere with Babel
      exclude: /node_modules/,
      use: {
        loader: 'babel-loader',
        options: options.babelQuery,
      },
    }, {
      // Do not transform vendor's CSS with CSS-modules
      // The point is that they remain in global scope.
      // Since we require these CSS files in our JS or CSS files,
      // they will be a part of our compilation either way.
      // So, no need for ExtractTextPlugin here.
      test: /\.css$/,
      include: /node_modules/,
      use: ['style-loader', 'css-loader'],
    }, {
      test: /\.(eot|ttf|woff|woff2|swf)$/,
      use: 'file-loader',
    }, {
      test: /\.(svg|jpg|png|gif)$/,
      loader: 'url-loader',
      options: {
        limit: 1024,
      },
    }, {
      test: /\.(svg|jpg|png|gif)$/,
      enforce: 'pre',
      loader: 'image-webpack-loader',
      exclude: [],
      options: {
        gifsicle: {
          interlaced: false,
        },
        optipng: {
          optimizationLevel: 7,
        },
        pngquant: {
          quality: '90-100',
          speed: 4,
        },
        mozjpeg: {
          progressive: true,
          quality: 65,
        },
      },
    }, {
      test: /\.html$/,
      use: 'html-loader',
    }, {
      test: /\.json$/,
      use: 'json-loader',
    }, {
      test: /\.(mp4|webm)$/,
      loader: 'url-loader',
      options: {
        limit: 10000,
      },
    }],
  },
  plugins: options.plugins.concat([
    new webpack.ProvidePlugin({
      // make fetch available
      fetch: 'exports-loader?self.fetch!whatwg-fetch',
    }),

    // Always expose NODE_ENV to webpack, in order to use `process.env.NODE_ENV`
    // inside your code for any environment checks; UglifyJS will automatically
    // drop any unreachable code.
    new webpack.DefinePlugin({
      'process.env': {
        NODE_ENV: process.env.NODE_ENV === 'production' || process.env.NODE_ENV === 'stage'
          ? JSON.stringify('production')
          : JSON.stringify(process.env.NODE_ENV),
        // React only optimize code with env set to `production`,
        // since we want stage environment have the same behavior, we explicitly add a new variable here.
        REAL_NODE_ENV: JSON.stringify(process.env.NODE_ENV),
      },
    }),

    new webpack.NamedModulesPlugin(),
  ]),
  resolve: {
    mainFields: [
      'browser',
      'jsnext:main',
      'main',
    ],
  },
  devtool: options.devtool,
  target: 'web', // Make web variables accessible to webpack, e.g. window
  performance: options.performance || {},
}
```

# [Loaders](https://webpack.js.org/loaders/)
- [babel-loader](https://github.com/babel/babel-loader)

# [Plugins](https://webpack.js.org/plugins/)
- HotModuleReplacementPlugin
- NoEmitOnErrorsPlugin
- NamedModulesPlugin
- DefinePlugin
- UglifyJsPlugin

# [Hot Module Replacement](https://webpack.js.org/guides/hot-module-replacement/)
1. Enabling Hot Module Replacement (HMR)
   - webpack-dev-server (options1)
     - [method 1] add `--hot` to webpack-dev-server cli command
     - [method 2] add `HotModuleReplacementPlugin` plugin and set `hot: true` in `devServer` of webpack.config.js
   - webpack-dev-middleware (options2)
     - webpack-hot-middleware
2. Using HMR to replace the root component
   ```diff
   import React from 'react';
   import ReactDOM from 'react-dom';
   import App from './containers/App';

   const render = () => {
     ReactDOM.render(
       <div>a UI</div>,
       document.getElementById('app')
     );
   };
 
   render();

   +if (module.hot) {
   +  module.hot.accept('./containers/App', () => {
   +    render();
   +  });
   +}
   ```
3. Adding React Hot Loader to preserve component state
   - install react-hot-loader
   ```
   $ yarn add react-hot-loader@next --dev
   ```
   - add to `.bablerc`
   ```diff
   {
   +  "plugins": ["react-hot-loader/babel"]
   }
   ```
   - add `react-hot-loader/patch` to the entry section of your `webpack.config.js`
   ```diff
   entry: [
   +  'react-hot-loader/patch', // RHL patch
     path.join(process.cwd(), 'app/app.js'),
   ]
   ```

# [Code Splitting](https://webpack.js.org/guides/code-splitting/)

# [Lazy Loading](https://webpack.js.org/guides/lazy-loading/)

# [Caching](https://webpack.js.org/guides/caching/)

# Reference
- [Webpack](https://github.com/webpack/webpack)
- [Hot reload all the things!](https://hackernoon.com/hot-reload-all-the-things-ec0fed8ab0)
- [React Hot Loader](https://gaearon.github.io/react-hot-loader/getstarted/)
- [猴子也能看懂的-React-教學-3](https://j6qup3.github.io/2016/08/15/%E7%8C%B4%E5%AD%90%E4%B9%9F%E8%83%BD%E7%9C%8B%E6%87%82%E7%9A%84-React-%E6%95%99%E5%AD%B8-3/)
- [Advanced WebPack Part 1 - The CommonsChunk Plugin](http://jonathancreamer.com/advanced-webpack-part-1-the-commonschunk-plugin/)
- [Advanced WebPack Part 2 - Code Splitting](http://jonathancreamer.com/advanced-webpack-part-2-code-splitting/)
- [Advanced WebPack Part 3 - Creating a custom notifier plugin](http://jonathancreamer.com/advanced-webpack-part-3-creating-a-custom-notifier-plugin/)
- [WebPack Code splitting with ES6 and Babel 6](http://jonathancreamer.com/webpack-code-splitting-with-es6-and-babel-6/)
- [Using webpack and react-router for lazyloading and code-splitting not loading](https://stackoverflow.com/questions/34925717/using-webpack-and-react-router-for-lazyloading-and-code-splitting-not-loading)
- [Webpack Plugins we been keepin on the DLL](https://medium.com/@soederpop/webpack-plugins-been-we-been-keepin-on-the-dll-cdfdd6cb8cd7)
- [High CPU usage](https://github.com/webpack/webpack/issues/1706#issuecomment-280060069)
  - adding `ignored: /node_modules/` to `watchOptions`
- [preload-webpack-plugin](https://github.com/GoogleChrome/preload-webpack-plugin)
- [React Universal Component 2.0 & babel-plugin-universal-import](https://medium.com/faceyspacey/announcing-react-universal-component-2-0-babel-plugin-universal-import-5702d59ec1f4)