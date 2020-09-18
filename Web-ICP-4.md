# JavaScript and JQuery

ICP 4 goes more in depth with using javascript and introduces the concept of jquery. We then learn how to use jquery to apply it to accessing API's. This section will briefly go over how to use these concepts to create a github user name search and a simple image hover webpage. 

[Object Oriented Programming](#object-oriented-programming)
* [Var vs. Let](#var-vs.-let)
* [this Keyword](#this-keyword)
* [Combining the ideas: Hover Image](#combining-the-ideas:-hover-image)

[Accessing API](#html)
* [XMLHttp Requests](#xmlhttp-requests)
* [Using AJAX](#using-ajax)
* [Combining the ideas: Github Search](#combining-the-ideas:-github-search)

[Summary and Lessons Learned](#summary-and-lessons-learned)

## Object Oriented Programming
#### Var vs. Let
Objects are frequently used in javascript. Objects are essentially a collection of saved values/properties. All the values used in javascript are objects. We do need to ensure we are using proper declaration of the objects. There are several variable declarations, but the ones I've used most frequently in my program were var and let. The main difference between the two is that var is function scoped while let is block  scoped. More information and examples of their use can be found [here](https://www.geeksforgeeks.org/difference-between-var-and-let-in-javascript/)

#### this Keyword
The this keyword is used to refer to a current object. Depending on how it is used, it can refer to many different things. It can be used as part of a function or simply alone. Below is the syntax:

for an example  of use in a function:

    fullName : function() {
  return this.firstName + " " + this.lastName;
    }

for an example of use alone:

    var x = this;

More information on the different types of useses can be found [here](https://www.w3schools.com/js/js_this.asp)

#### Combining the ideas: Hover Image
Using some of the basic ideas provided here, we can make make images appear into a desired location. Much of the code was already provided so instead, I'll focus on the functions to update and undo the image when viewed. Starting with the following webpage,

![hover 1](https://github.com/n-edmond/WebMobile-Programming/blob/master/Web/Web%20ICP%204/Documentation/hover%201.png)

we want to make it so when we hover on the image, it will appear in the desired location. This can be done by using let or var. I opted to use let since I wasn't going to use those objects frequently and had no need for them outside of the block. What we need to do is retrieve the images already provided then, place them into another section. This can be done like so:

    function upDate(previewPic) {//will update the image.This will not change the image back after the mouse is removed
    let src_retrieval = previewPic.getAttribute("src");//variable that retrieves the src from html
    let alt_retrieval = previewPic.getAttribute("alt");//variable that retrieves the alt from html
    document.getElementById('image').style.backgroundImage = "url('"+src_retrieval+"')";//this will change the image
    document.getElementById('image').innerHTML = alt_retrieval;//this will change the text
    }

The comments describe what each section will be doing. This should allow you to change both the text and image into its new location when the mouse is hovered over that image.

![hover 2](https://github.com/n-edmond/WebMobile-Programming/blob/master/Web/Web%20ICP%204/Documentation/hover%202.png)

We now need to make it so that when our mouse is moved, the image should disappear. We would need to do essentially the same concept but instead of inserting images, we are reverting them back to their original state. This can be done:

    let place_holder_val = document.getElementById('image');//creates a placeholder value that will retrieve the image from html page
    place_holder_val.style.backgroundImage = "url(' ')";//sets the image back to blank
    document.getElementById('image').innerHTML = "Hover over an image below to display here.";//sets the statement back to its original

You have now created a web page that will allow you to hover over images and have them appear elsewhere. The web page can be further adjusted to add new and interesting features.

## Accessing API
An API is a handy way of accessing a lot of information from a different source. It can be incredibly handy in many cases. A great deal of information about APIs and JQuery can be found [here](https://www.w3schools.com/js/js_api_intro.asp) and [here](https://www.w3schools.com/js/js_jquery_selectors.asp)

#### XMLHttp Requests
This can be used to request data from a server. Its helpful to retrieve information from APIs. It can be extremely useful because it allows you to request and retrieve data from a server for use and send out data to a server. 

#### Using AJAX
AJAX will use a combination of XML Http, JavaScript, and HTML DOM. It can allow for you to update parts of a page without the need to refresh it. It is interesting to use and samples with the use of AJAX can be found [here](https://www.w3schools.com/xml/ajax_examples.asp)

#### Combining the ideas: Github Search
We can combine some of the ideas mentioned here to help create a webpage that will provide information about a person using their github user name. Again, for this web page we already have starter code handy. So I will mostly focus on the function that will retrieve the information from github's API.

To retrieve information from an API, the general goal is to create the object and open a request. The format for doing so is:

    var xhttp = new XMLHttpRequest();//created xhttp request object
    xhttp.open('GET', "https://api.github.com/users/" + user, true);//opens the request

Once the request has been opened, you must now send it. This can be done with ```xhttp.send()```.

You can continue working on the starter code to make the information actually appear on the screen. I've ended up with something like this:

![search 1](https://github.com/n-edmond/WebMobile-Programming/blob/master/Web/Web%20ICP%204/Documentation/search%201.png)

## Summary and Lessons Learned
This ICP covered object oriented programming using JavaScript and using jquery to access APIs. It did allow for a good experience and shows the many ways you can manipulate your web page as desired. I did find the concepts with using and accessing data from APIs to be challenging so a good resource is always w3school and stack exchange.