# Angular and the Elements of Angular

ICP 5 covers angular and its many components. Angular is a very important because it can help create dynamic and interactive single page sites. It is used with TypeScript and provides more simplicity and ease of learning than AngularJs.
For this lesson, I will use angular to create a to do list web-page with a countdown timer. 

* [How to Use Product](#how-to-use-product)
* [How to Create Product](#how-to-create-product)
  * [app.component.ts](#app.component.ts)
     * [Creating the CountDown Function](#creating-the-countdown-function)
     * [Adding tasks to an Array](#adding-tasks-to-an-array)
     * [Completing and Deleting the Tasks](#completing-and-deleting-the-tasks)
  * [app.component.html](#app.component.html)
     * [Making our Items visible](#making-our-items-visible)

* [Summary and Lessons Learned](#summary-and-lessons-learned)


### How to Use Product
To do lists offer the benefit of being a simple way to stay organized and motivated. Our end result should will look like so:
![Results](https://github.com/n-edmond/WebMobile-Programming/blob/master/Web/Web%20ICP%205/Documentation/Results.png)

The To Do List is very simple to use and pretty intuitive. 

![CountDown](https://github.com/n-edmond/WebMobile-Programming/blob/master/Web/Web%20ICP%205/Documentation/CountDown.png)

The header contains both the countDown timer and the title of the Webpage. This timer is counting down from  24 September 2020 to 15 December 2020. 

![Add](https://github.com/n-edmond/WebMobile-Programming/blob/master/Web/Web%20ICP%205/Documentation/Add.png)

The user may add their desired tab by typing into the text box, then clicking the Add To List button

![Delete](https://github.com/n-edmond/WebMobile-Programming/blob/master/Web/Web%20ICP%205/Documentation/Delete.png)

The user may delete an item from their to do list by clicking the red delete button. This will remove the task from the page entirely and will no longer be visible.

![Complete](https://github.com/n-edmond/WebMobile-Programming/blob/master/Web/Web%20ICP%205/Documentation/Complete.png)

The user may simply mark an item as completed by clicking the green completed button. This will strike through the item on the to do list, leaving the task visible on the webpage. 


### How to Create Product
A to do list is a simple way to get used to Angular and provide a single web-page for its full effectiveness. For this explanation we will assume that you already have angular installed. If this is not the case, please click [here](https://cli.angular.io/).

Each section of the To Do List required different file types to create it. 

#### app.component.ts

##### Creating the CountDown Function
Starting with our component.ts file, It necessary to add 

    import { Component } from '@angular/core';
    import index from '@angular/cli';
    import {$} from 'protractor';
    import {style} from '@angular/animations';

    @Component({
    selector: 'app-root',
    templateUrl: './app.component.html',
    styleUrls: ['./app.component.css']
    })
    export class AppComponent {

These help define npms, define infrastructure for necessary components, and may offer debugging as desired. We then go on to declare  different public variables. 
    1. an object that is an array --> public items [];
    2. an object that will hold user inputs --> public newT
    3. an object that will hold your countDown timer --> countDown = new Date('INSERT DESIRED DATE TIME HERE').getTime();
    4. an object that will be used in the .html page to display the countDown variable --> demo:any

We can start off with creating the countdown timer since that is a pretty easy program to create. We will want to create a variable that will hold the current date so we have a starting value. This can be done using Date().getTime(). This allows you to retrieve the current date and time for your location. We should then create a variable that will hold the future date you wish to count down from. This can be done by subtracting the today variable from the countDown variable created earlier, like so: ```let future = this.countDownDate - today```.  We will then find it necessary to break down this future date by days, hours, minutes, seconds. For each variable we create, we will want to divide the future date by (number of milliseconds in a second * number of seconds in a minute * number of minutes in an hour * number of hours in a day). By setting the result to floor, this will provide you with the number of days until the future date. You will keep doing this process until you have all the desired variables. Concatenate the variables you've created into the demo variable created outside of the class and you are finished with this function.


##### Adding tasks to an Array
We will need a way to keep track of the to do tasks that the user inputs. This can be done using an array. We can create a function that will populate this array. We can create the function (I've titled mine submitNewItem() ) then begin by our outside object newT. If newT contains nothing, we do not want to add it to the array. If the newT is holding the user's input, we would want to push the object into the our array ( ```this.items.push(this.newT)``` ). After this is done, we can clear the newT variable for its next use. This function will now add the user inputs to the array. 

##### Completing and Deleting the Tasks
We will next want to create a way for the user to mark a task as complete or remove the task entirely. Both functions are relatively simple to accomplish. To mark a task as complete, we must name the function and pass an index parameter to it (I've used completeItem(i) ). We want to create an object that identifies a class by its name. This can be done using
 ```let task = document.getElementsByClassName('CLASS NAME HERE')as HTMLCollectionOf<HTMLElement>;```.

Note the HTMLCollection... section. This portion is necessary to be able to retrieve an item by its class name while in typeScript from our HTML page. This inclusion is necessary as our object cannot reach the class in the HTML page otherwise. We will then set the index of that object style to be a text decoration that will line through the word ( ``` task[i].style.setProperty('text-decoration', 'line-through') ``` ). This function is now complete. 

The function to delete an item is even simpler. We would only need to splice the array and delete one item at the given index. ( ``` this.items.splice(i, 1) ``` ). That function is completed and we may now begin with formatting our .html page to make our creations visible. 

#### app.component.html

##### Making our Items visible
We can call our countDown object we've created by using double curly brackets ( {{}} ). This allows you to reference angular into the html page. General formatting is as follows:
```<p>End of Semester<br>{{demo}}<br>Final Day: {{countDownDate | date}}</p>```

This will allow you to display your timer to the screen. 

We will next want to be able to display the buttons and text box to the user to start the program. 

 This can be done using the button tag and the click() event. This will allow you to display a button to the screen that, when clicked, will begin the process of adding the users input to the array. The syntax is ``` <button click()="submitNewItem()" class = "IF DESIRED"> WHAT YOU WANT TO CALL YOUR BUTTON </button> ```. This will not, however, display the to do task to the user. We can use one of the predefined angular directives to do so.

*ngFor is an angular directive that will allow you to loop through data. The leading asterisk is an essential part of the syntax and must be included. A bit of sample code can be found below: 

    *ngFor="let x of items; let index = index
     ......//insert formating as desired
     <div>{{x}}</div>

We will continue to make use of *ngFor to delete and mark items as completed. Deleting and marking an item as complete will both use similar syntax. By making use of the click() event, we can call the delete or complete functions form the previous page. When the user clicks the button, it will start the function as needed. It is created pretty similarly to the way we created our submit button. 

    <input (click)="deleteItem(index)" type="button"
             value="Delete" class="col-2 btn btn-danger">

With formatting using bootstrap, you can create a visually appealing website that will show the countdown, title, and task list to the user. If a primer is needed on bootstrap please check out this [link](https://www.w3schools.com/bootstrap/).

### Summary and Lessons Learned

Angular is a useful tool, particularly for single page web pages. There are many modules to its disposal and its ability to refresh as you code allows for quicker debugging and testing values. It allows for much creativity due to how easy it is to learn and begin using. There are many more resources out there that will create intricate and unique webpages. 