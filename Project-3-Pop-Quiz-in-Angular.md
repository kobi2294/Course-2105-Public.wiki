# Project 3 - Pop Quiz in angular
## Overview 
In this project we will practice our skills in angular components to build an multiple answers exam. The user will be presented with one question after another and will have to choose an answer to each question from a list of possibilities. The application will present the list of already answered questions, with the selected answer and the result, and when all questions are answered, it will display a proper message with the final score.

In the following link you can find a presentation with the project details: [Presentation](https://www.dropbox.com/s/rkhx8ge3lj5um6t/Description.pptx?dl=0)

## Step 1 - Model
* Define the `Question` object as an interface as shown in the presentation
* Define a list of prebuilt question objects as a constant

## Step 2 - Layout
* Implement the global CSS as shown in class
* Implement the layout of the app component according to the instructions in the presentation


## Step 3 - App view model
* Since the app component manages the entire application, implement all the data required for the application. Note that we need here not just the data required for the app component itself but the entire app. 
* Implement all the methods required for the entire app - Try to think what are **ALL** the actions that the user may perform and make sure you update all properties correctly

## Step 4 - Current Question Component
* Create a component that presents the current question. It will receive it from the app component as input. When the user clicks an answer, it will raise an event
    - Add the proper `@Input` properties
    - Add the proper `@Output` events
    - Add the proper actions that the user may perform in the component and implement them
    - Implement the UI in the html
    - Style nicely
* Place the component in the root component layout
* Wire the inputs and outputs
* Make sure the question presenter is only shown if the exam is still in progress

## Step 5 - The History Component
* Create the history component that presents all the questions asnwered so far
    - Add the proper `@Input` properties
    - Implement the UI in the html
    - Style nicely
* Place the component in the root component layout
* Wire the inputs

## Step 6 - The "Quiz Done" component
* Create the component
    - Accept an input with the score
    - Implement HTML
    - Style
* Place the component in the root component layout
    - Wire the inputs
    - Make sure it is only presented when the quiz is over



