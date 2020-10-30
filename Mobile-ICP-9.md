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

INSERT IMAGE HERE

They can then select any toppings they want. Only the meat will add additional costs. Once they have made their selections they can then chose from 2 options. The user can click the submit order button. This will open up the users installed email application and allow them to send their receipt. The app will then direct to a new page.

INSERT IMAGE HERE

The user could also select the order summary button. This will take the user to a new page, allowing them to view their order before going back to the main page and submitting the order.

INSERT IMAGE HERE

#### How to Create Product
This project requires the creation of 3 .java files and 3 .xml files. Due to similarities we will only focus on the major aspects of the MainActivity.java, OrderSummary.java, and activity_main.xml.

We start with the activity_main.xml. This section will set the layout for our application and help create the user interface. 
The more important aspects of this page is including the LinearLayout, checkedBox, and RelativeLayout tags. 


Some sample code is listed below:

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


            <EditText
                android:id="@+id/user_input"
                android:hint="Enter Order Name"
                android:inputType="textCapWords"
               .........
            />


            <TextView
                style="@style/HeaderTextStyle"
                android:layout_width="452dp"
                android:gravity="center_horizontal"
                android:text="Select Your Toppings"
                 .........
            />         

            <CheckBox
                android:id="@+id/pepperoni"
                android:text="Pepperoni"
                .........
            />
    </LinearLayout>
 

## Summary and Lessons Learned
This was an interesting project to accomplish. It does take a bit to get used to intents, but once you do it makes plenty of things a lot easier. This was a bit time consuming to do, but I learned quite a bit attempting this project

