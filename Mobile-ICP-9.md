# Mobile for Android: Developing food ordering applications

ICP 9 we go into detail of how to use layouts (which will define the application interface), views(which will define how what the user will see), and intents (which will allow you to request an action from a different component of your code).    

[How to Use and Create Product](#how-to-use-and-create-product)
* [How to Use Product](#how-to-use-product)
* [How to Create Product](#how-to-create-product)

[Summary and Lessons Learned](#summary-and-lessons-learned)

## How to Use and Create Product

#### How to use Product
This application will allow the user to select from multiple different toppings for their pizza, allow the user to view an order summary, and allow the user to submit their order and receive email confirmation.

The user begins by typing in the order name.

![selections](https://github.com/n-edmond/WebMobile-Programming/blob/master/Mobile/ICP9/Documentation/selections.png)

They can then select any toppings they want. Only the meat will add additional costs. Once they have made their selections they can then chose from 2 options. The user can click the submit order button. This will open up the users installed email application and allow them to send their receipt. The app will then direct to a new page.

![submit](https://github.com/n-edmond/WebMobile-Programming/blob/master/Mobile/ICP9/Documentation/submit.png) ![email](https://github.com/n-edmond/WebMobile-Programming/blob/master/Mobile/ICP9/Documentation/email.png) ![complete_page](https://github.com/n-edmond/WebMobile-Programming/blob/master/Mobile/ICP9/Documentation/complete_page.png)

The user could also select the order summary button. This will take the user to a new page, allowing them to view their order before going back to the main page and submitting the order.

![summary](https://github.com/n-edmond/WebMobile-Programming/blob/master/Mobile/ICP9/Documentation/summary.png) ![order_summary](https://github.com/n-edmond/WebMobile-Programming/blob/master/Mobile/ICP9/Documentation/order_summary.png)

#### How to Create Product
This project requires the creation of 3 .java files and 3 .xml files. Due to similarities we will only focus on the major aspects of the MainActivity.java, summary.java, and activity_main.xml.

We start with the activity_main.xml. This section will set the layout for our application and help create the user interface. 
The more important aspects of this page is including the LinearLayout, checkedBox, and RelativeLayout tags. These tags are benefiial for providing a layout that will display your creations as a list. You can set the orientation to be horizontal or vertical. RelativeLayout will position the children relative to its parents. In this app, it is mostly used to create a background image while still allowing the text to be visible and prevent image compression. With any of the LinearLayout or RelativeLayout, you must define the constraints for the items to follow. Some sample code is listed below:

    <RelativeLayout
        android:layout_width="match_parent"
        android:layout_height="match_parent">

         <ImageView
            android:src="@drawable/background"
            android:layout_width="match_parent"
            .........       
             />

           <LinearLayout
               android:layout_width="match_parent"
               android:layout_height="1370dp"
               android:orientation="vertical"
                .........
            >   
            <CheckBox
                android:id="@+id/pepperoni"
                android:text="Pepperoni"
                .........
            />
    </LinearLayout>

You may do something similar for the other 2 xml files. Format your application however you would like!

Next, the MainActivity.java file is used. This is where majority of the coding will be since this is what users would see upon starting up the app. 
 
To create an email function using intents, we must first create the email intent. The code ```Intent e_intent = new Intent(Intent.ACTION_SEND) ``` will allow you to create an intent with the goal of sending an email. Now that you have an intent created, we must set the type of email, who we are sending it to, what the subject line is, and what will be in the body. 
e_intent.setType("email type, i.e using plain/text") will set the type of email to be sent.
e_intent.putExtra(....) is used to complete a multitude of actions desired for email. Using this, you can specify what you would like to happen.
e_intent.putExtra(Intent.EXTRA_EMAIL, "sample@gmail.com") will send the email to the specified address. You may also use .setData(Uri.parse("....."))
e_intent.putExtra(Intent.EXTRA_SUBJECT, "subject") will populate a subject line with the specified string
e_intent.putExtra(Intent.EXTRA_TEXT, "body") will populate the body of an email with the specified string

When attempting to access the user's email, we may run into the issue of the user not having email capabilities. We can prevent issues by including ``` if (intent.resolveActivity(getPackageManager()) != null) {```. This statement will check if the user already has an email application installed on their phones. If they do, we can tell the function to use that email with ```startActivityForResult(Intent.createChooser(intent, "Choose an Email client :"),2)```. For this application instead of using startActivity, we use ```startActivityForResult(Intent.createChooser(intent, "Choose an Email client :"),2)```. This will ask the program to create a result (the number 2 in this case) when the activity is complete. It is used to allow the next activity to open as soon as the user sends the email. To do so, we have to specify what we would like to happen once we receive that result. Using the below code, we can direct the program to do something when the result is 2.

    protected void onActivityResult(int requestCode, int resultCode, Intent data) {
        super.onActivityResult(requestCode, resultCode, data);
        if (requestCode == 2) {
            //whatever you want the code to do. You can redirect to a new activity here.
     }

Redirecting to a new activity is an example of an explict intent. Using this will allow the user to see a new page once a certain action is completed. We can make use of these intents to create functions that will occur when the user presses a certain button with eventListners. Setting the onClick option to a function, this will allow the app to progress to the desired activity. Using these ideas, we can create a sendOrder, a sendEmail, and summary function. Try messing with different intents to generate the desired result. 

Once the user has requested the application to do something, we must now define what activity will occur. This can occur in our summary.java after setting up our activity_summary.xml. Our summary activity will display a list of items that the user has selected. Since that information is located on a separate activity, we need a way to access it. This can be done using intents [like so](https://stackoverflow.com/questions/15859445/how-do-you-pass-a-string-from-one-activity-to-another) or by directly calling it. In this code, the string containing the order summary is a global static variable. As such, we can access it by using ```MainActivity.desiredString```. This can be set up as soon as the activity is opened by placing it in the onCreate section. Accessing the string will allow us to display it to the user. Similar to the last ICP, we can set this string to a TextView by accessing its id. Once we have the id, we set the text to be equal to the string we've accessed, like so:

    String temp = MainActivity.orderSummaryMessage;
        TextView summary=(TextView)findViewById(R.id.list_order);//accessing the TextView by this id. 
    summary.setText(temp);//will set that TextView to display the string

The above is enough to give a start with the code and allow you to create a program similar to below:

![complete](https://github.com/n-edmond/WebMobile-Programming/blob/master/Mobile/ICP9/Documentation/complete.png)

## Summary and Lessons Learned
This was an interesting project to accomplish. It does take a bit to get used to intents, but once you do it makes plenty of things a lot easier. This was a bit time consuming to do, but I learned quite a bit attempting this project. Two concepts are crucial for creating the application: explicit and implicit intents. We need to create a function that will open the user's email app; this will be an implicit intent. 