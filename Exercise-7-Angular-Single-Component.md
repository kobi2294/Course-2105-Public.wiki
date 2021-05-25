# Exercise 7 Angular Single Components
## Goals
In the exercise we are going to practice our skills in very basic angular. We will:
* Practice using using the angular cli. Creating new projects, serving them, editing and debugging them.
* Practice writing components in typescript
* Practice creating component templates in html and css
* Practice the various types of bindings we have seen: content, events, directives and structural directives
* Practice the basic directives: `*ngFor`, `*ngIf`

## Overview
The application we will write calculates all the arithmetic operations on 2 operands. It will allow the user to enter 2 values, and then calculate their sum, difference, and product. 

* On the screen you will have a place where the user can enter 2 values: a and b. Use `<input type="number">` elements to allow the user to enter the values
* Under the input boxes, place a button with the caption: "GO!"
* Under the button, after the button is clicked, we should be able to see the sum, difference and product of **a** and **b**. For example if the user enters 5, 8, the screen should say:
    * 5 + 8 = 13
    * 5 - 8 = -3
    * 5 * 8 = 40

## Step 1 - Skeleton
* Create an angular application using the angular cli
* Open VsCode on the new project
* Run `ng serve` and browse to `localhost:4200` to see the default page
* Delete all the html from `app.component.html` and replace it with a "Hello World" message, save, go back to the browser and see that the page is displayed.

## Step 2 - View model
* Expose the properties needed for this view (hint, you will need at least the values that the use enters, and the results of each operation)
* Expose the methods that the use may perform (hint: change each one of the operands, and run the calculations).
* Implement the methods so that they modify the properties properly.
    * HINT: when you pass the value from input boxes, they always come as string. To convert a string to number user the `Number` function. For example `Number("15")` returns the number 15

## Step 3 - View
* Build the view. Add a main header ("Calculator")
* Add 2 input boxes. Next to them write "A" and "B" respectively. 
* Implement the input boxes `(input)` event so that they pass the values to the view model
* Implement the `GO` button so that it calculates the results
* Display the results under the button.
