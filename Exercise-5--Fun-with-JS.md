# Exercise 5 - JS
## Overview
In this exercise we will practice working with javascript in the browser and in nodeJS

## Goals
* Practice working with Javascript functions and objects
* Practice defining constructor functions
* Practice using the prototype to share functionality between objects of the same constructor
* Practice running the same Javascript both as nodeJS app and as web app.
* Challange - Practice solving the "lost `this`" problem

## Step 1 - Create an empty web app skeleton
* Create a new folder called `ex1-js`
* Create a file `index.html` inside of it
* Build the minimum skeleton of html file with `<DOCTYPE html>`, `<html>`, `<body>`, `<head>`, `<title>`
* Create a file `main.js` as well
* Link the html file to the js file. (using the `<script>` tag)
* print `Hello World` to the console
* Open the `index.html` file in **Chrome**, open `F12` and make sure that it works

## Step 2 - The `Calculator` object
* Define a constructor function that initializes a `Calculator` object
    - Accept 2 parameters: `a` and `b`
    - Initialize 2 own properties `a` and `b` and assign the respective parameter values
* Define 4 prototype methods:
    - `add()` - returns a + b
    - `subtract()` - returns a - b
    - `multiply()` - returns a * b
    - `log()` - writes to the console the sum, difference and product of a and b. **use the other methods for calculations**

## Step 3 - Testing
* Test with Calculator of 5, 10
* Test with another calculator
* Make sure you get the right results

## Step 4 - Challange
* call the log function of one of the calculators after a 2 seconds delay using the `setTimeout` function


