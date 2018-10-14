# Lab Assignment 2

### Team: 11-1


### Member: Merwan Abdelmajeed 1


### Member: Christian Skinner 47


##  Part 1


## Part 2

### Youtube url: https://www.youtube.com/watch?v=ZXXdCQ5K7Xo

### About

Part 2 is an ionic app where the user can enter a number into the text field and and if the input is valid, a number and non empty field, then the component will take the users input, validate it, make a API call to a Number facts rest service for the knowledge based API. With the returned info, the component will then take that and use the Text to Speech API to speak back to the user what the results/fact is about the inputted number.

![ionic](https://github.com/clszz6/CS551_11-1_LabAssignments/blob/master/LabAssignment2/documentation/Screen%20Shot%202018-10-13%20at%209.56.48%20PM.png)

### Plugin

From looking at the image above you can see the plugin that I added in to the ionic app which is the keyboard. This is important because mobile devices do not have built in keyboards anymore so the user will need something to enter information with.

### APIs

In the video you will be able to notice the 2 APIs used in this portion of the lab:

1. Text to Speech API

2. Number Facts API

The Results from the Number facts API is used in the Text to Speech API which will be spoke back to the user depending on the number they enter.


### Unit Tests
The unit tests that are used here are jasmine unit tests that are testing the functionality of the validText method. Which is making sure that the text the user enters is slightly validated before making the API call.


The function

![function](https://github.com/clszz6/CS551_11-1_LabAssignments/blob/master/LabAssignment2/documentation/Screen%20Shot%202018-10-13%20at%2010.35.21%20PM.png)

The unit tests for the function

![Unit tests](https://github.com/clszz6/CS551_11-1_LabAssignments/blob/master/LabAssignment2/documentation/Screen%20Shot%202018-10-13%20at%2010.28.15%20PM.png)