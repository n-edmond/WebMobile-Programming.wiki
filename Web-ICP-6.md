# REST APIS WITH ANGULAR

ICP 6 goes a bit more in depth with API usage and introduces the concept of restful APIs. We then learn a few services for angular to help access APIs that require keys. Restful APIs offer much flexibility by allowing multiple calls. It is not tied to only XML but to XML, JSON, etc. The downside of using Restul APIs is that you cannot maintain a state in rest. 

[Rest API](#rest-api)

* [Rest Operations](#rest-operations)
* [Angular HTTP Client](#angular-http-client)
* [Observables](#observables)

[How to Use and Create Product](#how-to-use-and-create-product)
* [How to Use Product](#how-to-use-product)
* [How to Create Product](#how-to-create-product)

[Summary and Lessons Learned](#summary-and-lessons-learned)


## Rest API

#### Rest Operations

#### Angular HTTP Client

#### Observables

## How To Use and Create Product

#### How to Use Product

This product is a webpage that will allow the user to input a type of food (say for example, pizza) and a location (i.e. New York, New York) to produce a list of possible recipes and restaurants nearby that will offer something similar to the food the user provided. 

The webpage will begin on a home page.

![about](https://github.com/n-edmond/WebMobile-Programming/blob/master/Web/Web%20ICP%206/Documentation/about.jpg)

This page will provide a brief description of the webpage and explain what it is supposed to do. The user can then click the 'Find a Recipe Button' to move to a new page. The new page will look similar to below:

![Find Recipe](https://github.com/n-edmond/WebMobile-Programming/blob/master/Web/Web%20ICP%206/Documentation/Find%20Recipe.jpg)

By typing in the type of food and the location (in this example pizza and Kansas City, MO) and clicking search, the webpage will present a list of 10 possible recipes and 10 venues that are related to the type of food provided. 

While the Contact Us tab is available to click, I did not have time to create a page to link it to. For now it serves no purpose than to indicate that one can be created if the web designer so pleases. 

If the user wishes go go back to the home page, this can be done by clicking the webpage title Find your Recipe!!! or the About US tab. 

#### How to Create Product

This webpage has majority of it already created for us. We will only focus on the function that makes use of the API and its key useage. 
The APIs we used in this program are linked to foursquare](#https://foursquare.com/) and [edamam](#https://developer.edamam.com/). Follow the prompts to receive your application id and client id. 

Place the client ids in the link as demonstrated below:

```https://api.edamam.com/search?q=chicken(THIS WILL SEARCH FOR CHICKEN RECIPES)&app_id= ENTER YOUR APPLICATION ID &app_key= ENTER YOUR CLIENT ID&from=0&to=3 (THIS WILL LIMIT DISPLAYS TO 3)&calories=591-722&health=alcohol-free```

This will take you to a page similar to this:

![API Results](https://github.com/n-edmond/WebMobile-Programming/blob/master/Web/Web%20ICP%206/Documentation/API%20Results.jpg)



## Summary and Lessons Learned
Restful APIs can have many uses, particularly if you need to access an API that requires a key. They allow for flexibility and versatility. It provides a simpler process where it functions as a response or request mechanism. 