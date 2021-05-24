# Exercise 6 Fun with Typescript
## Goals
In the exercise we are going to practice our skills in typescript. The goals of the exercise are:
* Practice using Visual studio code to work on typescript projects
* Practice the language features
* Practice using `tsc` and `tsconfig` to control the typescript compiler
* Practice running and debugging our code in vs code.

## Overview
The application we will write allows us to check the score on multiple answer exams. We will create an engine where we can create new exams, add questions to the exams, and then pass answers and get score results.

## Step 1 - Skeleton
* Create a nodejs project (folder)
* If it is not installed aready, install the typescript compiler `npm i -g typescript`
* Create a `tsconfig.json` file to manage your compilation. You can take it from [here](https://github.com/kobi2294/Course-2105-Public/blob/main/Day%2013/fun-with-ts/tsconfig.json), for example, or try to create your own.
* Create a `main.ts` file, and enter single line that writes something to the console. 
* Run the typescript compiler, and make sure you can run the js file that it creates using node
* EXTRA Challange - try creating a launch.json file using visual studio code and debugging the application using the vscode debugger

## Step 2 - The app
* Create a `Question` class with no methods, and the following properties:
    - `caption: string`
    - `answers: string[]`
    - `correctIndex: number` (the number of the correct answer inside the answers array)
* Create an `Exam` class (in a seperate file) that holds a private array of questions, and implement the following methods
    - `addQuestion(question:Question): void` - a method that adds the question to the private list of questions. **HINT** use the array method `push` in order to add an item to the array
    - `print(): void` - a method that goes over the exam and prints all questions and their possible answers to the console
    - `grade(answers: number[]): number` - a method that takes a list of answer indices and returns the score. The score is calculated as the percent of correct answer from the total number of questions. So if the student answered 3 answers correctly out of 4 questions, the score should be 75.

## Step 3 - Testing
* To the `main.ts` file, add code to create a new exam, fill it with 4 questions, and then grade it with 3 different sets of answers

Good luck 💯 
