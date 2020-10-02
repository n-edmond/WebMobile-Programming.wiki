# REST APIS WITH ANGULAR

ICP 6 goes a bit more in depth with API usage and introduces the concept of restful APIs. We then learn a few services for angular to help access APIs that require keys. Restful APIs offer much flexibility by allowing multiple calls. It is not tied to only XML but to XML, JSON, etc. The downside of using Restul APIs is that you cannot maintain a state in rest. 

[Rest API](#rest-api)
* [Angular HTTP Client](#angular-http-client)
* [Observables](#observables)
* [Rest Operations](#rest-operations)

[How to Use and Create Product](#how-to-use-and-create-product)
* [How to Use Product](#how-to-use-product)
* [How to Create Product](#how-to-create-product)

[Summary and Lessons Learned](#summary-and-lessons-learned)


## Rest API
#### Angular HTTP Client
This allows for reading of servers from a distance. It will essentially make and handle request to the server. HTTP request in angular are accessed using observables. 

#### Observables
Observables are declarative objects that will provide the support needed to messages. They are capable of delivering many types of values at once. This leads us to Rest Operations. 
#### Rest Operations
It is recommended that you use Rest APIs when you need to accomplish several things at once and there are certain things you want to do to a server.

- Get will retrieve information representation only. It will not modify that information provided by the given API and are relatively save to use. 
- Put will allow you to update your resources. 
- Patch will allow for small updates to resources.
- Delete will allow you to delete resources.
- Post will create subordinate resources.

A much more in depth coverage of the Rest Operations can be found [here](#https://restfulapi.net/http-methods/#get)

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

The completed page will look similar to below:

![Completed Product](https://github.com/n-edmond/WebMobile-Programming/blob/master/Web/Web%20ICP%206/Documentation/Completed%20Product.jpg)

#### How to Create Product

This webpage has majority of it already created for us. We will only focus on the function that makes use of the API and its key useage. 
The APIs we used in this program are linked to foursquare](#https://foursquare.com/) and [edamam](#https://developer.edamam.com/). Follow the prompts to receive your application id and client id. 

Place the client ids in the link as demonstrated below:

```https://api.edamam.com/search?q=chicken(THIS WILL SEARCH FOR CHICKEN RECIPES)&app_id= ENTER YOUR APPLICATION ID &app_key= ENTER YOUR CLIENT ID&from=0&to=3 (THIS WILL LIMIT DISPLAYS TO 3)&calories=591-722&health=alcohol-free```

This will take you to a page similar to this:

![API Results](https://github.com/n-edmond/WebMobile-Programming/blob/master/Web/Web%20ICP%206/Documentation/API%20Results.jpg)

We want to retrieve the information provided above and place it into our webpage for the user to see. We begin by editing the searh-recipe-component.ts file. This is an important piece of our code and can be accessed using the general format 

      this._http.get('https://api.edamam.com/search?q=' + this.recipeValue + '&' + this.rcredentials + '&from=0&to=10&calories=591-722&health=alcohol-free'
      ).subscribe(result => {
        this.recipeList = result['hits'];

        console.log(this.recipeList);
        },
        error => {
      });

We've explained the purpose of get above. The variables this.recipeValue or this.rcredentials refer to the user input of the food type (pizza) while the rcredentials is the client_id and app_id combined for readability. 

subscribe will keep your information essentially so the API can continue to be reached and used as needed. error=> will help provide a bit of error handling.  This is the main idea for accessing the information from an API. You can then go on the search-recipe.component.html page to begin editing and accessing the information as desired. You can create the UI in whichever way you desire. To make the information appear on the screen you will still need to use code similar to below:

```<div *ngFor="let recipe of recipeList" .....</div>```

This will allow you to iterate through an array of items as needed. 


## Summary and Lessons Learned
Restful APIs can have many uses, particularly if you need to access an API that requires a key. They allow for flexibility and versatility. It provides a simpler process where it functions as a response or request mechanism. 