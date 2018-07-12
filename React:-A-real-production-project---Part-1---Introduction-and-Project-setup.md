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
entry point: (index.js) source/index.jsx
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
$ touch tests.js
$ touch index.jsx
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
|   |   ├── test.js
|   ├── package.json
```

### 1.2 ECMAScript and Modern JavaScript
ECMAScript, literally changed the way a front-end developer work and think forever. I can go on and on about all the good things about ECMAScript but as so many already did, I suggested you read about it [here](https://itnext.io/why-you-should-use-es6-56bd12f7ae09) or in [suggested reading #5](https://medium.com/sons-of-javascript/javascript-an-introduction-to-es6-1819d0d89a0f).

The downside to ECMAScript is that it's not supported in all browsers yet. Although, some browsers natively support some of the features introduced in ECMAScript but that's not enough for us. Here, we introduce [Babel](https://babeljs.io/docs/en) to the bunch. Babel converts ECMAScript to legacy JavaScript code which can be run in every browser(maybe every-ish).

To start, go ahead and run the following command in your command line program:

```
npm install --save-dev babel-preset-env babel-preset-react babel-preset-stage-2 babel-core babel-loader
```

The command `npm install [package name 1] [package name 2] ... ` would install the packages you've requested. When you add `--save-dev` to this command, npm not only installs your packages but also adds them into your dependency lists in your package.json file. Go ahead and open your package.json file. You should be able to see a "devDependencies" object added your package.json file:

```
...
"devDependencies": {
    "babel-core": "^6.26.3",
    "babel-loader": "^7.1.5",
    "babel-preset-env": "^1.7.0",
    "babel-preset-react": "^6.24.1",
    "babel-preset-stage-2": "^6.24.1"
  }
```

Later, when you want to publish your code dependency lists would make sure that every package that your code needs to run smoothly are there. We will talk about this in more detail later. For now, lets see what are this packages that we installed:

* babel-core: This package contains the main mechanism for converting ECMAScript to legacy JavaScript.

* babel-loader: This package links babel to webpack for bundling ECMAScript codes. We will talk about this plugin in detail at [1.3 Modular JavaScript](#13-modular-javascript)

* babel-preset-env: This package contains the latest presets and plugins produced with people at babel. Each plugin implements one or more features introduced at different versions of ECMAScript. That being said, don't get yourself overwhelmed with this, it's just not that important for you, yet.

* babel-preset-react: This package contains all the features which you need to make babel work with react. Ain't this sweet?

* babel-preset-stage-2: This package contains yet more features, some of which are still not that stable. Is it really useful to us? It might be, for example when we'll talk about state management and Mobx we are gonna use decorator which are not yet included in preset-env. You can read more about what is this really mean [here](https://stackoverflow.com/questions/37251552/whats-the-difference-between-babel-preset-stage-0-babel-preset-stage-1-etc) but again, it's just not that important for you, yet.

The last thing that we have to do to wrap this section, is to create a config file for babel go ahead and type in your command line program:

```
touch .babelrc
```

then open your `.babelrc` file with a text editor and paste the following code in there:

```
{
    "presets": [
        [    
            "env",
            {
                "targets": {
                    "browsers": ["last 2 versions"]
                }
            }
        ],
        "react",
        [
            "stage-2",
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
            "env",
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
        "react",
...
```
easy enough, eh?

Next, we add `preset-stage-2` to the bunch:

```
...
        [
            "stage-2",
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

To setup webpack go ahead and create an empty file in your projects root folder and name it `webpack.config.js`.

```
$ touch webpack.config.js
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
|   |   ├── test.js
|   ├── package.json
|   ├── webpack.config.js
```
Now, open `webpack.config.js` with your favorite editor and paste the following code inside:

```

``` 
