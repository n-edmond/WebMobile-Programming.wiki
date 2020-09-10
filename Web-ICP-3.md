# Bootstrap and Java Script

ICP 3 contains basic code that introduces java script while making use of the concepts we are already aware of. We use a combination of these processes to create a simple rock paper scissors game with UI. ICP 3 also covers the basics of BootStrap and making responsive web pages. 

* [Creating a Rock Paper Scissors Game with Java Script](#creating-a-rock-paper-scissors-game-with-java-script)
    * Creating the Framework
    * Creating Functionality
    * Final Results 
* [Using Bootstrap](#using-bootstrap)
    * Creating the Header
    * Creating a Grid Using Bootstrap
    * Final Results

* [Summary and Lessons Learned](#summary-and-lessons-learned)

### Creating a Rock Paper Scissors Game with Java Script
Rock, Paper, Scissors is a simple game in which 2 players will throw out a fist, peace sign, or palm for rock, paper, scissors respectively. Rock will beat scissors but lose to paper; Paper will beat rock but lose to scissors; Scissors will beat paper but lose to rock; Like symbols will tie. This webpage will follow the same rules, have the user play vs the computer. The player will click one of the signs they wish to throw and the score will be kept. 

###### CREATING THE FRAMEWORK
To begin, you would first want to insert a button, image, icon of your choice. This will represent the UI for the symbols you would like to play. I opted to create a clickable image by using the code below:

    <button class = "selection" data-selection = "r"><input type="image" src="INSERT IMAGE LINK HERE" alt="Submit" width="150" height="150">
    </button>

By placing the above code inside ```<div class = "selections"></div>``` and creating the subclass selection, you can adjust your buttons to your desired shape. I opted to use the below formatting for my buttons in my .css file:

    .selection{/*formats the selection buttons*/
    background: none;
    border: none;
    outline: none;
    justify-content: center;
    }

The above code will allow my selection buttons to be centered and without a border/outline. You are free to further customize the buttons as desired to end up with a result akin to this:

![image 1](https://github.com/n-edmond/WebMobile-Programming/blob/master/Web/Web%20ICP%203/Documentation/image%201.png)

Note that my code does include a bit that will allow the image to get slightly larger when hovered over, however, it is not necessary for the game to function. 

##### CREATING FUNCTIONALITY
With the basic outline of your game created, we now have to make the game function. We begin by creating a .js file. This will be where we type java script code. The first thing I wanted to retrieve from my .html was the button that the user had selected. Notice that in my button creation, I created a data-selection section inside of the brackets. This was to help for future query selections. This can be done using ```const buttonSelect = document.querySelectorAll('[data-selection]')``` This will essentially save all choices that you have inserted for the button selections (i.e. "rock", "paper", "scissors"). Since this value should not change after it has been selected, it should be saved as constant. 

We would next want to save all possible win combinations. This can be done using many if/else statements or switch cases, but I opted to create an array instead. Creating a global array will allow me to not only access the array whenever it is needed, but it will allow me to add simple statements that can make the webpage more appealing. I have done so using the following structure:

    const SELECTIONS = 
    [//GLOBAL VARIABLE OF ALL POSSIBLE WIN COMBINATIONS
    {name: 'r', statement: "Rock", beats: 's'},
    ....
    ]

After creating the choice combinations, you can create the computer choice randomizer. This can be done by creating a function. A randomizer will allow a number to be generated within the boundaries that you set.  I've used the random function to have the computer select from a randomly generated number between 0 and the length of the array (which is 3). However, this number does not quite go up to 3; it instead goes to approximately 3. this can be fixed by using floor. Floor will round down to the nearest whole number, which will be 2. The code ```Math.floor(Math.random()* SELECTIONS.length)``` will have the random function chose between 0 and ~3, but round down so the options are 0-2. This number will be used as an index to return a value randomly from the array that was created earlier. 

You may now create the win conditions. Since an array is used and the win conditions are already listed in here, only a simple function is needed. We would need for our program to check if the users selection will actually beat the computers selection. The code is as follows:

    function wins(userChoice, compChoice){/*states that you win if conditions have been met*/
    return userChoice.beats === compChoice.name;//returns bool if both value and data type of the user beats option is the same as the comp choice name option

    }
The comments in the code will provide a line-by-line breakdown of what each section is intended to do. 

The next bit would be tracking choices. This can be down twofold. The first is to create a choice function. This function will allow the program to generate the computer's choice and do a win check. The function must contain: the function created for the computer player, and 2 variables each containing the win function. You may add more to this function to create fun displays, images, announcements, whatever you desire for your web page. 

You must also create a way to actually determine what each button click is assigned to. This can be done using an eventListener. The code

    buttonSelect.forEach(buttonSelect => {/*runs for each individual button*/
    buttonSelect.addEventListener('click', e => {//adds event for button click
        const selB = buttonSelect.dataset.selection; /*will retrieve the value of the button (r,p,s)*/
        const selection = SELECTIONS.find(selection => selection.name === selB )//loops through to find out what button the user has selected from the array
        choose(selection);/*function call here. for user and comp choice*/
    })
    })
will create an event for each of the buttons you've created and retrieve the data-selection info you've saved to each button. It will then loop through a created variable to find what the user has selected into the global array that was created earlier. You should call the function you've created just before this one here. This will essentially run the entire program. 

##### FINAL RESULTS
With a bit of fidgeting and adjusting as desired, you can end up with a page similar to below as a final product:

![image 2](https://github.com/n-edmond/WebMobile-Programming/blob/master/Web/Web%20ICP%203/Documentation/image%202.png)



### Using Bootstrap
Bootstrap can be used to provide simple formatting that will require less lines of code that using a style.css. Bootstrap can essentially contain libraries of completed classes for you to use and adjust as desired. We will create a simple resume page as an example of Bootstrap. 

##### CREATING THE HEADER
To begin, you must first include the following code into your ```<head></head/```:

    <meta name="viewport" content="width=device-width, initial-scale=1">
    <link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/css/bootstrap.min.css">
    <script src="https://ajax.googleapis.com/ajax/libs/jquery/3.5.1/jquery.min.js"></script>
    <script src="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/js/bootstrap.min.js"></script>

This will allow you to view the content with sizing appropriate for mobile phones and allow you to make use of the bootstrap libraries. You may then begin editing the .html page to create a general layout of how you would like to create your webpage. This course provided starter code to create this, so I will only briefly cover the mechanics. To create a header that will look similar to this:

![image 4](https://github.com/n-edmond/WebMobile-Programming/blob/master/Web/Web%20ICP%203/Documentation/image%204.png?raw=true)

you can use either ```<hr>``` to create a horizontal line or you can use a table. Using a table can offer a bit more formatting all at once so it can be accomplished like so:

    <div class="container">
    <table class="table"><!--inserting a table with 2 columns for the image, name and designation-->
        <thead>
        <tr>
            <th><img src="https://github.com/n-edmond/WebMobile-Programming/blob/master/Web/Web%20ICP%203/Documentation/SampleImages/bean.jpg?raw=true"
                     class="img-responsive" alt="Mr. Bean" width="100" height="100"><!--this will create a 100*100 image as the first column of the table head-->
            <th><!--this will create a secondary column head for the table-->
                <h1 class = "text-right" >Nehesia Edmond<br></h1><!--this will right justify the name, inserting a break forces it to still be part of the same column-->
                <h3 class = "text-muted">Computer Science Student</h3><!--this will slightly fade the designation so it is muted-->
            </th>
        </tr>
        </thead>
    </table>
    </div>

Review the code comments. They will explain what each element does. With a bit of adjusting you may also fix the margin of the table to allow it to be the smaller/larger.

##### CREATING A GRID USING BOOTSRAP
We would next like to add images and links describing any projects that you have completed. This can be done by creating a grid. Grids can help provide useful formatting for images, text, and links. This can be accomplished like so:

    <div class = "container"><!--using predefined classes from bootstrap to arrange the bottom row of images-->
    <div class="col-md-3"><!--used to place all the images on the same row-->

        <!--image is 555*300 CHANGING FROM DEFAULT IMAGE SIZE TO MAKE IT MATCH OTHER IMAGES-->
        <img src="https://github.com/n-edmond/WebMobile-Programming/blob/master/Web/Web%20ICP%203/Documentation/SampleImages/app1.png?raw=true" class="img-responsive" alt="image" width="555" height="300">
        <h3>APPIFY</h3><!--TO DO STEP 3-->
        <p><a href="https://github.com/n-edmond/WebMobile-Programming/blob/master/Web/Web%20ICP%203/Documentation/SampleImages/app1.png">https://github.com/n-edmond/WebMobile-Programming//Documentation</a></p>
    <!--INSERT MORE CODE AS DESIRED-->    </div>

By formatting as desired, you may end up with a result similar to this:

![image 6](https://github.com/n-edmond/WebMobile-Programming/blob/master/Web/Web%20ICP%203/Documentation/image%206.png?raw=true)

##### FINAL RESULTS
Combining all the elements listed above, you can end up with a final product similar to this:

![image 7](https://github.com/n-edmond/WebMobile-Programming/blob/master/Web/Web%20ICP%203/Documentation/image%207.png?raw=true)

### Summary and Lessons Learned

ICP 3 covered the basics of java script and boot strap. While the class did mention a few possible bits of code you can use, I used other resources to help me accomplish the code, namely w3school and stackexchange. With the bit of code provided here you should be able to create a simple rock paper scissors game and a small resume web page.  
This ICP provided a great opportunity to combine all the elements of what you have learned so far to create a simple and appealing webpage. Bootstrap in particular can be very useful, however, it was not super intuitive for me to use and the resources listed above provided much more support 