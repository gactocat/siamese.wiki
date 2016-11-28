## project の作成

ディレクトリの作成

```
$ mkdir siamese
$ cd siamese/
```


github に push (この後でやる `npm init` で github の情報が入って便利)。

```
$ git init
$ touch README.md
$ git add .
$ git commit -m "add README.md"
$ git remote add origin git@github.com/gactocat/siamese.git
```

npm を初期化する。

```
$ npm init -y
```

## webpack

webpack のインストール。
`webpack-dev-server` は開発用のサーバー。
`webpack-hot-middleware` は、開発中のファイル変更を hot に反映するやつらしい。
`webpack-dev-middleware` を追加している人もいるけど、web-ack-dev-server が参照していて、それだけで良さそうなので入れない。

```
$ npm install --save-dev webpack webpack-dev-server webpack-hot-middleware style-loader css-loader file-loader
```

webpack の設定ファイルを作成する。

#### webpack.config.js
```
module.exports = {
    entry: {
        html: "./src/index.html",
        jsx: "./src/index.jsx",
    },
    output: {
        path: __dirname + "/dist",
        filename: "bundle.js",
    },
    module: {
        loaders: [
            { test: /\.html$/, loader: "file?name=[name].[ext]" },
            { test: /\.css$/, loader: "style!css" },
        ]
    }
};
```

雛形となるhtml、js、cssを作成する。

**src/index.html**
```
<html>
    <head>
        <meta charset="utf-8">
    </head>
    <body>
        <script type="text/javascript" src="bundle.js" charset="utf-8"></script>
    </body>
</html>
```

**src/index.jsx**
```
require('./main.css');
document.write('hello.');
```

**src/main.css**
```
body {
    background: yellow;
}
```

`npm` で `webpack` を呼び出せるように、 `package.json` に `start` と `build` を追加する。

```package.json
  // (略)
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1",
    "start": "webpack-dev-server --hot --inline --progress --colors",
    "build": "webpack --progress --colors"
  },
  // (略)
```

設定が正しいことを確認するために、開発用のサーバーを起動する。

```
$ npm start
```

ログにエラーがなければ、ブラウザで http://localhost:8080 にアクセスして確認する。
`hello.` と表示されていれば `js` が、背景が黄色ければ `css` が正しく読み込まれている。

またビルドコマンドを実行して、 `dist/index.html` と `dist/bundle.js` が生成されることを確認する。

```
$ npm run build
```

> 参考：
> [webpack getting start](http://webpack.github.io/docs/tutorials/getting-started/)

## Babel

Babel をインストールする。

```
$ npm install --save-dev babel-loader babel-core babel-preset-es2015 babel-preset-stage-1 babel-runtime babel-plugin-transform-runtime
```

`webpack.config.js` に、 `babel-loader` を追加する。

```webpack.config.js
    // (略)
    module: {
        loaders: [
            { test: /\.html$/, loader: "file?name=[name].[ext]" },
            { test: /\.css$/, loader: "style!css" },
            { test: /\.jsx?$/, exclude: /node_modules/, loader: "babel-loader" }
        ]
    }
    // (略)
```

Babel の設定ファイルを作成する。

```.babelrc
{
  "presets": ["es2015", "stage-1"],
  "plugins": ["transform-runtime"]
}
```

> 参考：
> [Using Babel](https://babeljs.io/docs/setup/#installation)

## ESLint

ESLint が入っていなければインストール。

```
$ npm install -g eslint
```

ESLint を初期化する。
今回は最も厳格な AirBnB で。 pure JS のプロジェクトにしたいので json で。

```
$ eslint --init
? How would you like to configure ESLint? Use a popular style guide
? Which style guide do you want to follow? AirBnB
? What format do you want your config file to be in? JSON
```

かっこわるいから拡張子を消す。

```
$ mv .eslintrc.json .eslintrc
```

`eslint-loader` などをインストールする

```
$ npm install --save-dev eslint-loader eslint-plugin-import eslint-plugin-jsx-a11y babel-eslint
```

`webpack.config.js` に `preLoader` を追加する。

```webpack.config.js
        // (略)
        preLoaders: [
            { test: /\.jsx?$/, exclude: /node_modules/, loader: "eslint-loader"}
        ],
        // (略)
        eslint: {
            configFile: './.eslintrc',
        },
        // (略)
```

> 参考：
> [Command Line Interface](http://eslint.org/docs/user-guide/command-line-interface)
> [eslint-loader](https://www.npmjs.com/package/eslint-loader)

## .gitignore の追加

.gitignore を追加する。

```.gitignore
node_modules
dist
```

## React

React をインストールする。

```
$ npm install --save react react-dom
$ npm install --save-dev babel-preset-react
```

`.babelrc` の `preset` に `react` を追加する。

```.babelrc
{
  "presets": ["es2015", "react", "stage-1"],
  "plugins": ["transform-runtime"]
}
```

`index.html` に `div` を追加する。

```index.html
<html>
<body>
+   <div id="root"></div>
    <script type="text/javascript" src="bundle.js" charset="utf-8"></script>
</body>
<!-- 略 -->
```

`index.jsx` を `ReactDOM` で render する。

```index.jsx
import React from 'react';
import ReactDOM from 'react-dom';
import './main.css';

ReactDOM.render(
  <h1>Hello, world!</h1>,
  document.getElementById('root')
);
```

> 参考：
> [using react from npm](http://facebook.github.io/react/docs/package-management.html#using-react-from-npm)

## material-ui

material-ui

Material-UI をインストールする。
react-tap-event-plugin に依存するため、併せてインストール。

```
npm install --save material-ui
npm install --save react-tap-event-plugin
```

index.jsx で material-ui を使ってみる。

```
import React from 'react';
import ReactDOM from 'react-dom';
import MuiThemeProvider from 'material-ui/styles/MuiThemeProvider';
import AppBar from 'material-ui/AppBar';
import injectTapEventPlugin from 'react-tap-event-plugin';
import './main.css';

injectTapEventPlugin()

const App = () => (
  <MuiThemeProvider>
    <AppBar
      title="Title"
      />
  </MuiThemeProvider>
);

ReactDOM.render(
  <App />,
  document.getElementById('root')
);
```