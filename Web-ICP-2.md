# Introduction to HTML and CSS

ICP 2 contains basic code that introduces the concepts of paragraphs, headings, ordered/unordered lists, div/span elements, block/inline elements, clickable images, and videos in an HTML document. This section also will cover the basics of CSS inclusion through the creation of a simple homepage.  

[HTML](#html)
* [Headings](#headings)
* [Div and Span Elements](#div-and-span-elements)
* [Paragraphs](#paragraphs)
* [Ordered and Unordered Lists](#ordered-and-unordered-lists)
* [Block and Inline Elements](#block-and-inline-elements)
* [Video Inclusion](#video-inclusion)

[CSS](#css)
* [Additional Information](#additional-information)

[Summary and Lessons Learned](#summary-and-lessons-learned)

## HTML

#### **Headings**
Headers are an important part of a webpage. They inform you about the topic of the page or specific sections of the page you are looking at. They are simple to use too! using ```<h1></h1>``` will allow you to create a header of the largest size. You can decrease the size of the header by incrementing the number by 1. Clever usage of spans can allow for you to create a header similar to this:

![Header](https://github.com/n-edmond/WebMobile-Programming/blob/master/Web/Web%20ICP%202/Documentation/Header.png)

#### **Div and Span Elements**
Divs will allow you to make changes to an entire block of text. This can be done using the code structured below:

    <div>
    ....
    </div>

By inserting styles between the braces (like so ```<div style= "...">```, you may make changes to the entire block without using CSS. 

Spans will allow you to make changes (multiple or singular) to an entire line of text. This can be done by using the code similar to this ```<h1><span style= "color:darkred; font-family:Verdana; font-weight:bold"  >JOKER</span></h1>```. You may add as much or few as you would like and it is a good way to do many things with a single line. 

#### **Paragraphs**
Paragraphs are a simple bit of code used to create paragraphs in HTML. By using the code below, you could easily type a very simple sentence in the color white:

    <p style = "color: white" > This is a test sentence
    </p>
    
You can provide emphasis on a word buy using the ```<em>insert word</em>```. This will italicize the words between the symbols. You can further improve the style of your text by adding ```<strong>insert text</strong>```. This will allow you to place word(s) in boldface. Expanding on the formatting as desired, you can end up with something similar to the image below!

![Complete paragraph](https://github.com/n-edmond/WebMobile-Programming/blob/master/Web/Web%20ICP%202/Documentation/Complete%20paragraph.png)

#### **Ordered and Unordered Lists**
Ordered and unordered lists will allow you to make numbered and bullet styled lists respectively. You can make an ordered list using the code

    <ol>
      <li>insert text here</li>
      ....
    </ol>

To create an unordered list, you use the same style to create the list. 

    <ul>
      <li>insert text here</li>
      ...
    </ul>

using those ideas you can create list similar to the image below

![Lists](https://github.com/n-edmond/WebMobile-Programming/blob/master/Web/Web%20ICP%202/Documentation/Lists.png)

#### **Block and Inline Elements**
Block elements will essentially form a block on a web page. They can be done many ways including using articles, tables, and videos.
Inline elements are those contained within block elements, affecting single or multiple words. Sample code for this include using span. If you would like more tags that will use block or inline elements or would just like more information about them, you can find them can be found [here](https://www.w3schools.com/html/html_blocks.asp)

#### **Video Inclusion**
There may be times one desires to add a video to the web page. This can be done by including code similar to: ```<iframe width="500" height = "400" src = "https://www.youtube.com/embed/AdOu1lvxD7M"></iframe>```. Note that for the youtube video to work correctly, you must change /watch? in the youtube link for example, to embed/. You should then be able to click and watch the video at the specified dimensions like below. 

![Video](https://github.com/n-edmond/WebMobile-Programming/blob/master/Web/Web%20ICP%202/Documentation/Video.png)

## CSS

#### **Additional Information**
CSS is used to help style a web page in a way that is more pleasing and detail than would be if done in html. There are a plethora of ways that you can organize and arrange your code to make the webpage more appealing using CSS. One simple example would be adjusting the styling of the ordered (numbered) list. Using the code

    a{
    font-size: 14px;
    margin-left: 25px;
    list-style-type: upper-roman;
    } 

in conjunction with ```<ol class = "a> ....</ol>``` will provide a table similar to below. 

This code is inserted in the .css file. This is done by creating a new file and selecting Stylesheet. Give the file your desired name. 

![CSS](https://github.com/n-edmond/WebMobile-Programming/blob/master/Web/Web%20ICP%202/Documentation/CSS.png)

Return back to the .html file and include the code ```<link href="fileName.css" type="text/css" rel="stylesheet">``` to access the styles saved in the .css

#### **Summary and Lessons Learned**

This ICP served to provide understanding of commonly used tags in HTML to produce a page that is pleasing to view and easy to navigate. It is a fun and simple way to help to familiarize one with HTML formatting while still allowing the user to have the freedom to test their creativity. Using these basic concepts, you can easily create a web page that is intricate and ambitious. While I did not give an example of every bit of code I used, the basics provided here were enough to allow me to write the html codes for ICP 2. 


_written by N. Edmond for CS 490 on 2 Sept 2020_