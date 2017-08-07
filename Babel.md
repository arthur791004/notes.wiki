# Babel

# Usage
## Via `.babelrc`
```
// .babelrc
{
  "presets": [
    ["env", {
      "modules": false,
      "useBuiltIn": true,
      "targets": {
        "browsers": [
          "> 1%",
          "last 2 versions",
          "not ie <= 11",
        ]
      }
    }],
    "react",
    "stage-0",
    "flow",
  ],
}
```

# Basic
- [babel-cli](https://babeljs.io/docs/usage/cli/)
- [babel-core](https://babeljs.io/docs/core-packages/)
  - Babel compiler core
- [babel-eslint](https://github.com/babel/babel-eslint)
  - allows you to lint ALL valid Babel code with the fantastic ESLint
  - You only need to use babel-eslint if you are using types (**Flow**) or experimental features not supported in ESLint itself yet
- [babel-loader](https://github.com/babel/babel-loader)
  - Webpack plugin for Babel

# Preset
- [babel-preset-env](https://babeljs.io/docs/plugins/preset-env)
  - automatically determine the Babel plugins and polyfills you need based on your supported environments
- [babel-preset-react](https://babeljs.io/docs/plugins/preset-react/)
  - include preset-flow
- [babel-preset-flow](https://babeljs.io/docs/plugins/preset-flow/)
- [babel-preset-stage-0](https://babeljs.io/docs/plugins/preset-stage-0/)

# [Env](https://babeljs.io/docs/usage/babelrc/#env-option)
- You can use the env option to set specific options when in a certain environment
- The env key will be taken from process.env.BABEL_ENV, when this is not available then it uses process.env.NODE_ENV if even that is not available then it defaults to "development".
- Environments
  - development, production, test
- Notes
  - If you want your command to work across platforms, you can use [cross-env](https://github.com/kentcdodds/cross-env)

# Plugins
- [react-loadable/babel](https://github.com/thejameskyle/react-loadable#babel-plugin)
  - for `react-loadable`
- [module-resolver](https://github.com/tleunen/babel-plugin-module-resolver)
  - This plugin allows you to add new "root" directories that contain your modules
- [polished](https://github.com/styled-components/babel-plugin-polished)
  - Compile polished helper functions at build time
- [dynamic-import-node](https://github.com/airbnb/babel-plugin-dynamic-import-node)
  - transpile import() to a deferred require() for node

# Troubleshooting
- babel-loader is slow!
  - exclude `node_modules`
  - using the `cacheDirectory` option
- babel is injecting helpers into each file and bloating my code!

# Reference
- [Babel](https://babeljs.io/)