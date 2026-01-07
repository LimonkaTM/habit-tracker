# Introduction

## Purpose

**Habit tracker** is a web application that is designed to track user habits with a visual display of progress.

## Document conventions

MVP (minimum viable product) is a test version of the application with a minimal set of functions that allow you to solve key user problems.

The progress bar is an interface element that visually displays the process of performing a certain operation.

A user session is a process that begins when the application is launched and ends when the user completes working with the application.

Digital technology - mobile devices, personal computers, etc.

## References

# Overall Description

## Product features

The following applies to the MVP functionality:

- display of user habits with the progress bar of the set goal
- adding a new custom tracking habit
- removing a habit from the user's habits list
- saving user data across multiple sessions on a single device

## Operating environment

The application supports any digital technology that supports modern browsers, which in turn support JavaScript processing.

## Design and implementation constraints

Programming and markup languages: JavaScript (ES6), HTML5, CSS3  
Libraries and frameworks: SCSS/SASS, Vite, Mocha.js , Chai,js   
Data transfer format between client and server: JSON (localStorage)

## User documentation

The use of special documentation for the use of the application is not provided. The application interface has hints when you hover over interactive elements - buttons, input fields, links. There is a user's help, which can be viewed using the corresponding section of the application.

# System features

## System feature app.habit.show_all

### Description and priority

The function displays all the habits added by the user.

### Stimulus/Response sequences

The function is triggered when the application page is opened/refreshed and when the data in the local storage is updated (deleting/adding a habit by the user). 

### Functional requirements

The function transfers data from the local storage or array (habits). The function goes through each element of the local storage or array, adds a component (HTML markup) to the page body. If the local storage and array are empty, the function will add a component with the text - "No habits yet. Add a habit."

## System feature app.habit.add

### Description and priority

Adds a new user habit.

### Stimulus/Response sequences

The function starts when you click the "Add" button in the input form.

### Functional requirements

During the execution of the function, the auxiliary user input validation function is called. After the entered data has been verified, the function adds data about the new habit to the habit array and calls the function to save data about the new habit to the local storage. If the validation function returns an error, the data will not be saved to the habits list.

## System feature app.habit.delete

### Description and priority

The function deletes the data about the habit from the list of habits.

### Stimulus/Response sequences

The function starts when you click on the button with the trash can icon ("Delete").

### Functional requirements

The function updates deletes an element by id habit from the array of habits, calls the function of updating the local storage and the function of re-rendering the list of habits.

## System feature app.habit.done

### Description and priority

Allows you to indicate that an action has been completed out of habit at the moment.

### Stimulus/Response sequences

The function starts when you click on the "Done" button or on the checkmark button.

### Functional requirements

The function finds a habit by id and changes its status to completed. Calls the update function of the local storage. Calls the app.progress.calc function.

## System feature app.progress.calc

### Description and priority

The function calculates the ratio of the current progress of the habit to the target percentage.

### Stimulus/Response sequences

Called when calling app.habit.done.

### Functional requirements

The function takes a habit id as input, calculates the ratio of current progress to the target, and returns it to a numeric value as a percentage.

## System feature app.form.validate

### Description and priority

Validates the data entered by the user in the form to add a new habit.

### Stimulus/Response sequences

It is called in when you click on the form submission button - "Add".

### Functional requirements

The function checks the formats of the entered data.

## System feature app.localstorage.save

### Description and priority

Updates the data in the local storage based on the data in the habits array.

### Stimulus/Response sequences

It is called whenever the data in the habits array changes.

### Functional requirements

Uses the browser's localStorage API. Stores data in JSON format.

# External interface requirements

The application uses the WebAPI - localStorage to store data about previously entered user habits between sessions.

# Non functional requirements

## Performance requirements

A caching mechanism must be implemented to prevent frequent updates to the local storage.   
The application must have an adaptive interface for different device resolutions.

## Software quality attributes

Code written in JavaScript must pass tests using Mocha.js and Chai.js.   
JavaScript code must be written in accordance with ES6. The code should consist of modules and components that will be combined in the endpoint app.js/index.html.

## Software quality attributes

User input forms must be validated to prevent various types of cyber attacks.