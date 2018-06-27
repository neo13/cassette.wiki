# React: A real production project - part 1 - Introduction and Project setup
Author: [@neo13](http://neo13.github.io/)

Level: Medium

Prerequisites: None, Familiarity with ECMAScript and basic software engineering concepts is a pro

### Abstract

&emsp; This article has two main parts. In first part we introduce React, ECMAScript and a multitude of related tools and libraries. This part is dominantly theoretical and describes the underlying concepts and technologies that is either used 
by or inspired react. The second part describes a setup for a react project and helps readers create and customize their own setup.

### Table of Contents
1. [Table of Contents](#table-of-contents)
2. [Table of Figures](#table-of-figures)
3. [Introduction](#1-introduction)

### Table of Figures
1. [MVC Architecture](#11-mvc-architecture), image from [Wikipedia](https://en.wikipedia.org/wiki/Model%E2%80%93view%E2%80%93controller) 

## 1. Introduction
**React** is a JavaScript library focused on creating reusable user interface components, created by [@jordwalke](https://github.com/jordwalke). It was extensively used by Facebook and Instagram and It was open sourced in 2013. Over the past years, react has became one of the dominantly used frameworks in Front-end development([please see](https://medium.com/javascript-scene/top-javascript-libraries-tech-to-learn-in-2018-c38028e028e6)).

In order to describe what and how react does what it does we need to first talk a little bit about [architecture patterns](#11-mvc-architecture), specifically MV* architectures. If you're not really into theories and want to jump right into action promptly, you can disregard this part and [get started](#4-getting-started).

Later on we talk a little about dependency management.  ECMAScript 

### 1.1. MVC Architecture
Model-View-Controller is a software architecture pattern which breaks a project into three interconnected sections.

<p id="figure-1" align="center"><img width="250" src="https://upload.wikimedia.org/wikipedia/commons/a/a0/MVC-Process.svg" alt="Figure 1: MVC Architecture, image from wikipedia" title="Figure 1: MVC Architecture, image from wikipedia"></p>

*Model* represents the section of solution which handles data. Model is highly dependent on problem domain and not much on application. On the other hand, *View* denotes the part of solution which presents data to user. In contrast to Model, View is highly dependent on application and less on application. A Model-View pattern on its own can be useful for a number of problems, however an overwhelming number of problems require a mechanism to fully interact with user. Interaction with user can be viewed from two general perspectives: 1. presentation of data to user, and 2. manipulation of data by user. *Controller* is the section which lets user manipulate data in various ways.

For more information about MVC, a very easy to read article by [@adamwattis](https://github.com/adamwattis/) can be found [here](https://medium.freecodecamp.org/simplified-explanation-to-mvc-5d307796df30)

In recent years, MVC pattern has been extensively used in Back-end web development with examples as glorious as *ruby on rails*, *django* and my favorite *Laravel*. In front-end, however, 

## 4. Getting started 