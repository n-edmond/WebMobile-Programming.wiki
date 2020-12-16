
**_Our Story_**
* [Who We're Here For](#who-were-here-for)
* [What Problems Have Arisen](#what-problems-have-arisen)
* [When Did the Problem Take Place](#when-did-the-problem-take-place)
* [Why is This a Problem](#why-is-this-a-problem)

**_Product Information_**
* [About Our Product](#about-our-product)
* [Data Retrieved for Product Creation](#data-retrieved-for-product-creation)
* [How to Use Product](#how-to-use-product)

_**Product Contributions**_
* [Edmond](#edmond)
* [Osuala](#osuala)
* [Helm](#helm)

_**References**_
* [References Used](#references-used)


--------------------------------------------------------------------------------------------------------------------

 _**Our Story**_

###### Who We're Here For
Many students’ school lives are incredibly busy. In addition to balancing several courses and their workloads, they must also balance social obligations and earning money to pay bills. This disproportionately affects lower-income students. Due to these competing responsibilities, many things can slip through the cracks. The further students progress in their education, they have less time for other obligations. Around forty percent of all college students work thirty hours a week, and a quarter holds full-time jobs while being full-time students. Twenty-two percent of students are also parents. People need to unwind and decompress from their many obligations at times, lest they suffer burnout. With all of this in mind, their time can become
saturated and hard to manage. These students would benefit from a method to help keep track of and organize their obligations.

###### What Problems Have Arisen
One of the college students’ most pressing issues is time management and assignment organization. These students would benefit from having a method to manage their time. However, it is common for students to struggle to find time to learn how to plan or create planners themselves which can lead to them feeling overwhelmed, stressed, and frustrated causing students to be perpetually behind in assignments. Their exhaustion, unfortunately, then leads to other issues with catching up with familial/social obligations and work requirements while trying to catch up with assignments. Additionally, assignments can simply be forgotten by students.

###### When Did the Problem Take Place
Time management is a skill that many students lack. This problem, unfortunately, becomes far more prominent when students attain their first real bit of independence as they transition to college life. Their responsibilities expand, coupled with unforeseen circumstances that can derail planning and execution. Most of these events happen in college and other institutions of higher learning. Students’ learning how to manage their time effectively would go a long way in helping them ensure success in their academic pursuits.

###### Why is This a Problem
Time management may have become a greater issue as the idea of two hours of studying per credit hour became more commonplace. This disproportionally affects low-income and minority communities, as they tend to have to work in college to support their academic advancement. They are also far more likely to see downward trends in their grades as their work obligations approach or exceed forty hours a week. We can lighten the load for these students, even if only a little, with an event planner. 


_**Product Information**_
###### About Our Product
This application is an Event Planner. It is a one-stop application that provides many of the most commonly required processes to help benefit students in their educational pursuits. The goal of our product is to allow our users, specifically students, to focus on their assignments and tasks without the concern of forgetting about work. We aim to provide a simple, stress-free environment to help increase and improve student productivity. 

###### Data Retrieved For Product Creation
This application uses google's API which requires an OAuth to be able to use it. The developer would need to obtain that information. When the API is accessed, one would need to access the user's calendar and get the events table. That information is then parsed and added to the Individual view where the user will be able to view that information. 

This application also uses the Youtube API which requires a key to be able to use it. The developer would need a Google account to be able to generate a key for further access. When the API is created, we would need the channel ID and playlist ID, both of which can be accessed from certain parts of the YouTube URL. From there, we would want to access the number of videos and the videos themselves. This information would be saved and displayed to the user as a scrolling list of choices to choose from.

###### How to Use Product
Weekly View
The application will begin on a login screen. The user must register if they do not already have an account After completing their registration, the user may log in. The app will ask the user to provide their information. This information is not mandatory and they may opt to not include it. Launching the planner will direct the app to the page.

![logIn](https://github.com/n-edmond/WebMobile-Programming/blob/master/Final%20Project/Documentation/logIn.png)

Once the user has filled out the form, they will be directed to the main page showing a selection of choices a user may make. 

![complete_list](https://github.com/n-edmond/WebMobile-Programming/blob/master/Final%20Project/Documentation/complete_list.png)

Weekly View allows the user to see a 7-day window of their upcoming events. This tab will take you to a new activity that will display a list of weekdays. The user can then select one of those days, bringing up a new activity that will display the events scheduled for that day.

![weekly](https://github.com/n-edmond/WebMobile-Programming/blob/master/Final%20Project/Documentation/weekly.png)

Calendar View allows the user to see their upcoming events in a month-to-month format. This tab will take you to a new activity that will display the google calendar app. The user can add events as desired.

![monthly](https://github.com/n-edmond/WebMobile-Programming/blob/master/Final%20Project/Documentation/monthly.png)

University Bookstore will allow the user to purchase books needed for their course work. This tab will redirect to the UMKC.bookstore page where there the user can browse as desired.

![university](https://github.com/n-edmond/WebMobile-Programming/blob/master/Final%20Project/Documentation/university.png)

University Email will allow the user to access their student email as needed. This tab will redirect to the UMKC student log in for their emails. They would then log in as needed.

![EmailProcess](https://github.com/n-edmond/WebMobile-Programming/blob/master/Final%20Project/Documentation/EmailProcess.png)

Educational Resources contain a vast source of data. There, the user will be able to search for study material based on their majors. This tab will redirect to a Library System.

![education](https://github.com/n-edmond/WebMobile-Programming/blob/master/Final%20Project/Documentation/education.png)


Mindfulness contains videos offering meditation to help destress. This tab will redirect to a new activity, which will display youtube videos. The user may then scroll down and select a video choice.

![mindfulness](https://github.com/n-edmond/WebMobile-Programming/blob/master/Final%20Project/Documentation/mindfulness.png)

Entertainment contains various links to some of the most commonly used social media. This tab will contain 6 selections that the user may choose from. Each selection will redirect to a new page where the user may then log in to access their information.

![warGame](https://github.com/n-edmond/WebMobile-Programming/blob/master/Final%20Project/Documentation/warGame.png)


![otherA](https://github.com/n-edmond/WebMobile-Programming/blob/master/Final%20Project/Documentation/otherA.png)


_**Product Contributions**_

###### Edmond
Edmond was in charge of the layout of the main page, starter code,  and youtube API implementation. The product makes use of many different views including card, layout, relative, and recycler. The youtube API is used to display the video by accessing the channel's Id and the video Id. It is then displayed in recycler view and is allowed to play using YouTube View. Many public libraries were implemented. She also implemented the data sharing tab in the OCEL.AI webpage. 

###### Osuala
Osuala was in charge of database implementation and management. He created the Login and Registration activities. There, new users are able to register with their email addresses and a 6-digit password. Upon registration, the user will be able to log in and get access to the app's valuable resources and features. Their email address is also authenticated with Firebase. Users who have already created an account can immediately sign in to the app or stay signed in as long as they wish. They can also logout from the app, to keep their events private. He also implemented the applications tab in the OCEL.AL webpage. 

###### Helm
Helm was in charge of the Google API Implementation and general application debugging. Working with Osuala, they implemented the capabilities to connect the Weekly and Monthly Views to the google calendar. This is done by accessing the user's locally stored google calendar events for the selected day of the week. these events are then returned as a table that the program will parse through and apply to the proper day in the weekly view. The user is then able to view the events as desired. He also implemented the storytelling tab in the OCEL.AI webpage. 

_**References**_

###### References Used

“10 Time Management Tips For Students,” GradePower Learning, 28-May-2019. [Online]. Available: https://gradepowerlearning.com/10-time-management-tips-students/. [Accessed: 25-Sep-2020].

“Balancing Work and Learning: Implications for Low-Income Students,” CEW Georgetown. [Online]. Available: https://cew.georgetown.edu/cew- reports/learnandearn/. [Accessed: 25-Sep-2020].

C. N. Davidson, “Inside Higher Ed,” Academics should rethink the way they assign homework (opinion), 13-May-2020. [Online]. Available:
https://www.insidehighered.com/advice/2020/05/13/academics-should-rethink-way-they-assign-homework-opinion. [Accessed: 25-Sep-2020].

R. V. Adams and E. Blair, “Impact of Time Management Behaviors on Undergraduate Engineering Students’ Performance,” SAGE Open, vol. 9, no. 1, Jan. 2019.

B. K. Britton and A. Tesser, “Effects of time-management practices on college grades.,” Journal of Educational Psychology, vol. 83, no. 3, pp. 405–410, Sep. 1991.


**_Resources used to understand how to implement certain processes are listed below:_**

https://stackoverflow.com/questions/56890382/not-show-androidx-appcompat-widget-toolbar/56890572

https://developer.android.com/jetpack/androidx/releases/cardview

https://developer.android.com/topic/libraries/support-library/packages#design

https://developer.android.com/training/appbar/setting-up

https://developers.google.com/youtube/v3
