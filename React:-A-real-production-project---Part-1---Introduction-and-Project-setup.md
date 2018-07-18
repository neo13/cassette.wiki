# React: A real production project - part 1 - Introduction and Project setup
Author: [@neo13](http://neo13.github.io/)

Level: Beginner

Prerequisites: None, Familiarity with ECMAScript and basic dependency management is encouraged

Suggested reading List:
1. [Top JavaScript Libraries & Tech to Learn in 2018](https://medium.com/javascript-scene/top-javascript-libraries-tech-to-learn-in-2018-c38028e028e6)
2. [What is MVC, and how is it like a sandwich shop?](https://medium.freecodecamp.org/simplified-explanation-to-mvc-5d307796df30)
3. [Introduction to Webpack 4](https://medium.com/beginners-guide-to-mobile-web-development/introduction-to-webpack-4-e528a6b3fc16)
4. [JavaScript Modules: A Beginner’s Guide](https://medium.freecodecamp.org/javascript-modules-a-beginner-s-guide-783f7d7a5fcc)
5. [JavaScript — Just another introduction to ES6](https://medium.com/sons-of-javascript/javascript-an-introduction-to-es6-1819d0d89a0f)
6. [How to Download & Install Node.js - NPM on Windows](https://www.guru99.com/download-install-node-js.html)
7. [How to Install Node.js and NPM on a Mac](http://blog.teamtreehouse.com/install-node-js-npm-mac)
8. [How To Install Node.js on Ubuntu 16.04](https://www.digitalocean.com/community/tutorials/how-to-install-node-js-on-ubuntu-16-04)
9. [An Overview of JavaScript Testing in 2018](https://medium.com/welldone-software/an-overview-of-javascript-testing-in-2018-f68950900bc3)

## 1. Setting up your environment

### 1.1 Folder structure
Lets start by creating an empty folder. I assume that you've already taken care of installing Node and NPM; if not, you can find many good tutorials and instructions which can help you with this task. I also provided a couple of links in the suggested readings. Now that you have node and NPM, run a command line program and enter the empty folder you created.(commands might be different in Windows, however there is such thing as bash-shell support in windows 10 which you can read about [here](https://www.windowscentral.com/how-install-bash-shell-command-line-windows-10) )

```
$ mkdir cassette
$ cd cassette
$ npm init
```

The command `npm init` initializes your project and creates a file `package.json`. Follow the provided instructions to create your package.json file:

```
package name: (cassette) cassette
version: (1.0.0) 0.0.1
description: Cassette is modular html5 music player powered by React 
entry point: (index.js) source/index.html
test command: [leave it empty for now]
git repository: https://github.com/neo13/cassette
keywords: React, html5-audio-tag, player
author: @neo13
license: (ISC) MIT
```
If you have already set up a git repository go ahead and add it to your package file, if not leave it for now. You can alter this file later. I've set my license to MIT, if you don't know what that is I suggest that you read [this](https://medium.com/shakuro/software-licenses-explained-77f4f18ebeb1). Your folder should look something like this for now:

```
..
├── cassette
|   ├── .
|   ├── package.json
```

The next step would be to create the folder which will contain your source code later.

```
$ mkdir source
$ cd source
$ mkdir components
$ touch index.jsx
$ touch index.html
```

Your folder should look something like this for now:

```
..
├── cassette
|   ├── .
|   ├── source
|   |   ├── .
|   |   ├── components
|   |   ├── index.jsx
|   |   ├── index.html
|   ├── package.json
```

### 1.2 ECMAScript and Modern JavaScript
ECMAScript, literally changed the way a front-end developer work and think forever. I can go on and on about all the good things about ECMAScript but as so many already did, I suggested you read about it [here](https://itnext.io/why-you-should-use-es6-56bd12f7ae09) or in [suggested reading #5](https://medium.com/sons-of-javascript/javascript-an-introduction-to-es6-1819d0d89a0f).

The downside to ECMAScript is that it's not supported in all browsers yet. Although, some browsers natively support some of the features introduced in ECMAScript but that's not enough for us. Here, we introduce [Babel](https://babeljs.io/docs/en) to the bunch. Babel converts ECMAScript to legacy JavaScript code which can be run in every browser(maybe every-ish).

To start, go ahead and run the following command in your command line program:

```
npm install --save-dev @babel/preset-env @babel/preset-react @babel/preset-stage-2 @babel/core "babel-loader@^8.0.0-beta.4"
```

The command `npm install [package name 1] [package name 2] ... ` would install the packages you've requested. When you add `--save-dev` to this command, npm not only installs your packages but also adds them into your dependency lists in your package.json file. Go ahead and open your package.json file. You should be able to see a "devDependencies" object added your package.json file:

```
...
"devDependencies": {
    "@babel/core": "^7.0.0-beta.54",
    "@babel/preset-env": "^7.0.0-beta.54",
    "@babel/preset-react": "^7.0.0-beta.54",
    "@babel/preset-stage-2": "^7.0.0-beta.54",
    "babel-loader": "^8.0.0-beta.4"
  }
```

Later, when you want to publish your code dependency lists would make sure that every package that your code needs to run smoothly are there. We will talk about this in more detail later. For now, lets see what are this packages that we installed:

* @babel/core: This package contains the main mechanism for converting ECMAScript to legacy JavaScript.

* babel-loader: This package links babel to webpack for bundling ECMAScript codes. We will talk about this plugin in detail at [1.3 Modular JavaScript](#13-modular-javascript). 

* @babel/preset-env: This package contains the latest presets and plugins produced with people at babel. Each plugin implements one or more features introduced at different versions of ECMAScript. That being said, don't get yourself overwhelmed with this, it's just not that important for you, yet.

* @babel/preset-react: This package contains all the features which you need to make babel work with react. Ain't this sweet?

* @babel/preset-stage-2: This package contains yet more features, some of which are still not that stable. Is it really useful to us? It might be, for example when we'll talk about state management and Mobx we are gonna use decorator which are not yet included in preset-env. You can read more about what is this really mean [here](https://stackoverflow.com/questions/37251552/whats-the-difference-between-babel-preset-stage-0-babel-preset-stage-1-etc) but again, it's just not that important for you, yet.

The last thing that we have to do to wrap this section, is to create a config file for babel go ahead and type in your command line program:

```
touch .babelrc
```

then open your `.babelrc` file with a text editor and paste the following code in there:

```
{
    "presets": [
        [    
            "@babel/preset-env",
            {
                "targets": {
                    "browsers": ["last 2 versions"]
                }
            }
        ],
        "@babel/preset-react",
        [
            "@babel/preset-stage-2",
            {
                "decoratorsLegacy": true
            }
        ]
    ]
}
```

Here, we tell babel which presets and plugins we need for our project. First, we add `preset-env`:

```
...
        [    
            "@babel/preset-env",
            {
                "targets": {
                    "browsers": ["last 2 versions"]
                }
            }
        ],
...
```

Here, we declare that we need `preset-evn`. Also, we declare that we want to target the last 2 version of all the mainstream browsers. This is a new feature which is added to babel-6.x and you read all about it [here](https://babeljs.io/docs/en/babel-preset-env)

Then we declare that we need `preset-react`:

```
...
        "@babel/preset-react",
...
```
easy enough, eh?

Next, we add `preset-stage-2` to the bunch:

```
...
        [
            "@babel/preset-stage-2",
            {
                "decoratorsLegacy": true
            }
        ]
...
```

Similar to `preset-env` not only we stated that we need `preset-stage-2` but also stated that we need to use decorators feature. You can read more about stage-2 and its plugins [here](https://babeljs.io/docs/en/babel-preset-stage-2)

With this configuring babel is done and we are ready to move on, at least for now.


### 1.3 Modular JavaScript
We are gonna use Webpack and npm to install and bundle our modules. If you're not still sure what is a JavaScript module and how we are going to use it, go ahead and read about in [suggested reading #4](https://medium.freecodecamp.org/javascript-modules-a-beginner-s-guide-783f7d7a5fcc). Also, if you're not familiar with webpack, [@drenther](https://github.com/drenther) has wrote a good introductory blogpost about it which you can find in [suggested reading #3](https://medium.com/beginners-guide-to-mobile-web-development/introduction-to-webpack-4-e528a6b3fc16). 

To setup webpack go ahead and create an empty file in your projects root folder and name it `webpack.common.js`.

```
$ touch webpack.common.js
```

`webpack.common.js` contains all the settings that are common between your production and development mode. Now, go ahead and create some specific files for your production and development modes:

```
$ touch webpack.development.js
$ touch webpack.production.js
```

Your folder should look something like this for now:

```
..
├── cassette
|   ├── .
|   ├── source
|   |   ├── .
|   |   ├── components
|   |   ├── index.jsx
|   |   ├── index.html
|   ├── .babelrc
|   ├── package.json
|   ├── package-lock.json
|   ├── webpack.common.js
|   ├── webpack.development.js
|   ├── webpack.production.js
```
**Note** that there is a file named `package-lock.json` in your projects root directory. Read all about this file and why is it created [here](https://docs.npmjs.com/files/package-lock.json).

Now's a good time to install all the packages which make webpack work. Go ahead and paste the following line in your command line program:

```
npm install --save-dev webpack webpack-cli webpack-dev-server webpack-merge clean-webpack-plugin html-webpack-plugin style-loader css-loader sass-loader node-sass mini-css-extract-plugin autoprefixer postcss-loader file-loader uglifyjs-webpack-plugin
```

While your packages are getting installed, lets talk about what all this packages are and what they do and more importantly why do we need them:

* webpack: Webpack is a bundling tool. It gets all our code and creates a bundle which later we can add to our html file. You can read more about webpack in our [suggested reading #3](https://medium.com/beginners-guide-to-mobile-web-development/introduction-to-webpack-4-e528a6b3fc16).

* webpack-cli: The "cli" at the end of this package indicates that this package creates an command line interface for webpack, which later on would save us from tons of headaches.

* webpack-dev-server: This packages creates a simple static server which we will use to test our code. Of course, this server is not good enough for production and should be replaced with a proper server before you decide to publish your code(most of the times you don't even need to worry about it, this is job for back-end developers.)

* webpack-merge: Webpack 4 introduced a new feature which lets us split our production configuration from our development configuration. To do that we create a common configuration which consists of settings which are shared between production and development environment, then using this package we merge that common configuration with environment specific settings and create a new configuration. We can also, create two totally different sets of configurations(which is how we did it before webpack 4) but this way you minimize your code duplicity.

The rest of packages are not really essential for this tutorial, however I found them to be quite useful and I think adding them here (if only to advocate the best practice) would make this tutorial more practical.

* clean-webpack-plugin: This plugin removes the previously build bundles and keeps everything tidy and manageable.

* html-webpack-plugin: This is very handy package which helps you create and use your html files with webpack.

* style-loader: One of the good things about modular programming is the fact that you can separate your code into different components. This would help simplify your code, give it a good structure and reduce the cost of maintenance. We already know that webpack is handling this process for JavaScript file but you can also extend it to styling. This package lets you load a style file into your JavaScript module, enabling you to separate and localize your styles to your components. We will talk about this a little bit more at the end of this tutorial but I'm sure styling would have its very own tutorial before the end of this series.   

* css-loader: This package helps webpack resolve css dependencies (which are stated by `@import` clause in your css files).

* sass-loader: SASS is a super-set of css language which brings lots of good features such as variables to css. This package enables webpack to work with SASS stylesheets. 

* node-sass: The main code which translates SASS to css. It's crucial for your webpack to work properly with SASS stylesheets but you just have to install it and that's it. 

* mini-css-extract-plugin: This package lets webpack to output translated and resolve css styles into different files or chunks. The problem with style-loader is that it embeds the styling into our JavaScript code which is not very good for production build. This plugin actually solves this problem for our production environment.  

* autoprefixer: Some CSS features come in forms of browser dependent syntax. A simple example would be `border-radius`; Although most of current browser support this syntax the way it is but maybe a couple years ago you had express it as browser specific, like this:
```
...
.round {
  /* Safari 3-4, iOS 1-3.2, Android 1.6- */
  -webkit-border-radius: 12px; 

  /* Firefox 1-3.6 */
  -moz-border-radius: 12px; 
  
  /* Opera 10.5, IE 9, Safari 5, Chrome, Firefox 4, iOS 4, Android 2.1+ */
  border-radius: 12px; 
}
/* example from https://css-tricks.com/almanac/properties/b/border-radius/ */

``` 
This package in combination with postcss-loader does this for you, so you would be sure that you support more older browser. Of course, you probably won't be able to do this for all out-dated browsers.

* postcss-loader: Postcss makes sure that your css code is compatible with most of browsers, as we talked about above. [Here's](https://medium.com/@sunilk/postcss-the-end-of-global-css-is-here-4e645575805b) a good post about this technology and why is it useful.

* file-loader: Similar to what we said about stylesheets, our work would be much more easier if we could localize our static assets (for example images or fonts) to each component. This package lets us do exactly that. We talk about this more when we write our first component.

* uglifyjs-webpack-plugin: This package helps us minimize our code. Read about it [here](https://en.wikipedia.org/wiki/Minification_(programming))

After installing all them packages, your package.json file should look something like this:

```
...
  "devDependencies": {
    "@babel/core": "^7.0.0-beta.54",
    "@babel/preset-env": "^7.0.0-beta.54",
    "@babel/preset-react": "^7.0.0-beta.54",
    "@babel/preset-stage-2": "^7.0.0-beta.54",
    "autoprefixer": "^9.0.0",
    "babel-loader": "^8.0.0-beta.4",
    "clean-webpack-plugin": "^0.1.19",
    "css-loader": "^1.0.0",
    "file-loader": "^1.1.11",
    "html-webpack-plugin": "^3.2.0",
    "mini-css-extract-plugin": "^0.4.1",
    "node-sass": "^4.9.2",
    "postcss-loader": "^2.1.6",
    "sass-loader": "^7.0.3",
    "style-loader": "^0.21.0",
    "uglifyjs-webpack-plugin": "^1.2.7",
    "webpack": "^4.16.1",
    "webpack-cli": "^3.0.8",
    "webpack-dev-server": "^3.1.4",
    "webpack-merge": "^4.1.3"
  },
...
```

Ok, now that we know what's what, at least to some extent, lets start setting up our webpack configurations. To start, lets open `webpack.common.js` in your favorite text editor and paste the following code there:

```
const path = require('path');
const HtmlWebpackPlugin = require('html-webpack-plugin');
const CleanWebpackPlugin = require('clean-webpack-plugin');

module.exports = {
  entry: {
    app: './source/index.jsx'
  },
  resolve: {
    extensions: ['.js', '.jsx', '.css', '.scss']
  },
  module: {
    rules: [
      {
        test: /\.(js|jsx)$/,
        exclude: /node_modules/,
        use: {
          loader: 'babel-loader'
        }
      },
      {
        test: /\.(png|svg|jpg|gif)$/,
        use: [
          'file-loader'
        ]
      },
      {
        test: /\.(woff|woff2|eot|ttf|otf)$/,
        use: [
          'file-loader'
        ]
      },
    ]
  },
  plugins: [
    new CleanWebpackPlugin(['dist']),
    new HtmlWebpackPlugin({
      title: 'Cassette',
      template: './source/index.html',
      filename: 'index.html'
    })
  ],
  output: {
    filename: '[name].bundle.js',
    path: path.resolve(__dirname, 'dist')
  }
};
``` 

Now, let see what's what here:

1. `const path = require('path');`: This line of our code loads path library. This library is very handy when working with OS paths. You can read all about it [here](https://nodejs.org/api/path.html).

2. `const HtmlWebpackPlugin = require('html-webpack-plugin');`: Similar to line 1, this line of code is also about loading a nodejs library. If you recall, we talked a little bit about html-webpack-plugin before and now your gonna see it at work.

3. `const CleanWebpackPlugin = require('clean-webpack-plugin');`: As we said before, this plugin removes previous builds and keeps your dist folder tidy. Now we get to see how to use it. Here, we load it to our configuration file.

3. `module.exports = { ... }`: This part of nodes module management syntax. You can read all about it [here](https://nodejs.org/api/modules.html). What is important to us is that we should put the webpack configuration in `module.exports` as an Object (a.k.a dictionary). Next we see what this configurations are.

4. `entry: { app: './source/index.jsx' },`: 