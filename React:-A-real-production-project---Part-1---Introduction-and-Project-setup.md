# React: A real production project - part 1 - Introduction and Project setup
Author: [@neo13](http://neo13.github.io/)

Level: Medium

Prerequisites: None, Familiarity with ECMAScript and basic dependency management is encouraged

Suggested reading List:
1. [Top JavaScript Libraries & Tech to Learn in 2018](https://medium.com/javascript-scene/top-javascript-libraries-tech-to-learn-in-2018-c38028e028e6)
2. [What is MVC, and how is it like a sandwich shop?](https://medium.freecodecamp.org/simplified-explanation-to-mvc-5d307796df30)
3. [Introduction to Webpack 4](https://medium.com/beginners-guide-to-mobile-web-development/introduction-to-webpack-4-e528a6b3fc16)
4. [JavaScript — Just another introduction to ES6](https://medium.com/sons-of-javascript/javascript-an-introduction-to-es6-1819d0d89a0f)
5. [How to Download & Install Node.js - NPM on Windows](https://www.guru99.com/download-install-node-js.html)
6. [How to Install Node.js and NPM on a Mac](http://blog.teamtreehouse.com/install-node-js-npm-mac)
7. [How To Install Node.js on Ubuntu 16.04](https://www.digitalocean.com/community/tutorials/how-to-install-node-js-on-ubuntu-16-04)
8. [An Overview of JavaScript Testing in 2018](https://medium.com/welldone-software/an-overview-of-javascript-testing-in-2018-f68950900bc3)

## 1. Setting up your environment

### 1.1 Folder structure
Lets start by creating an empty folder. I assume that you've already taken care of installing Node and NPM; if not, you can find many good tutorials and instructions which can help you with this task. I also provided a couple of links in the suggested readings. Now that you have node and NPM, run a command line program and enter the empty folder you created.

```
$ mkdir cassette
$ cd cassette
$ npm init
```

The command `npm init` initializes your project and creates a file `package.json`. Follow the provided instructions to create your package.json file:

```
package name: (test) cassette
version: (1.0.0) 0.0.1-beta
description: Cassette is modular html5 music player powered with React 
entry point: (index.js) source/index.jsx
test command: [leave it empty for now]
git repository: https://github.com/neo13/cassette
keywords: React, html5-audio-tag, player
author: Aaron <aderakhs@ualberta.ca>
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

### 1.2 Dependency Management
We are gonna use Webpack and npm to install and resolve our packages. To setup webpack go ahead and create an empty file and name it `webpack.config.js`.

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
```


