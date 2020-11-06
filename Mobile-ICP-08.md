# Mobile for Android: Developing simple log in applications

ICP 8 is the first to begin covering mobile applications. Mobile applications have become increasingly common for users and are incredibly beneficial. It is essential, therefore, to become knowledgeable of applications' processes and how to use and develop apps.   

[How to Use and Create Product](#how-to-use-and-create-product)
* [How to Use Product](#how-to-use-product)
* [How to Create Product](#how-to-create-product)

[Summary and Lessons Learned](#summary-and-lessons-learned)

## How to Use and Create Product

#### How to use Product
This program is a simple log in/ log out app. The user will log in and it will take them to a home page that will direct them to the newest android for purchase. The application is straight forward. The user must enter their credentials like below.

![SignIn](https://github.com/n-edmond/WebMobile-Programming/blob/master/Mobile/ICP8/Documentation/SignIn.png)

Incorrect credentials will be met with an error message and the user must try again.

![Invalid](https://github.com/n-edmond/WebMobile-Programming/blob/master/Mobile/ICP8/Documentation/Invalid.png) 

Once the user has logged in, they will be directed to a new page that will simply contain a link.

![Home](https://github.com/n-edmond/WebMobile-Programming/blob/master/Mobile/ICP8/Documentation/Home.png)

The user can click the link to be directed to the android website.

![Android](https://github.com/n-edmond/WebMobile-Programming/blob/master/Mobile/ICP8/Documentation/Android.png)

When the user is done browsing, the user just needs to click the logout button and they will be directed back to the log in page 

![logout](https://github.com/n-edmond/WebMobile-Programming/blob/master/Mobile/ICP8/Documentation/logout.png)


#### How to Create Product
This is a relatively simple app to make though, with enough creativity, you can make this app do quite a bit. Be sure to have created the files: HomeActivity.java and MainActivity.java under the java folder, and under the res/layout folder create the activity_home.xml and activity_main.xml files. 

The first thing you would want to edit is the AndroidManifiest.xml to include the code ```<uses-permission android:name="android.permission.INTERNET"/>``` above the application tag. This will allow you to connect to the internet and should be included in future code. 

On the activity_main.xml file, you have the option of using the design or code tab to edit the general layout of the username and password sections. For simplicity I've included some code snippets below but feel free to play around with the design tab to familiarize yourself with android studios. 

We can create the SIGNIN button, the username and password blocks by following the instructions below. Please note that you must include constraints for each section to prevent the items from changing positions when the application is run. These code snippet will only include a sample constraint and not all the necessary constraints. You must include them when you create your application. 

To create the SIGNIN button:

    <Button
        android:id="@+id/button" //id tag used to differentiate between different buttons and if you need to create a function using this
        android:layout_width="134dp"
        android:layout_height="65dp"
        android:onClick="myLogin" 
        android:text="LogIn"
        app:layout_constraintBottom_toBottomOf="parent"
        .... 
    />
Note the ```android:onClick = "MyLogin"```. This is a function we will be creating later. 

To create the username block:

    <EditText
        android:id = "@+id/username" //this tag must be included. We will be making use of this later
        android:layout_width="366dp"
        android:layout_height="wrap_content"
        android:hint="Username"
        android:inputType="textPersonName" //if you desire privacy as you type the letters, use "textPassword: instead
        ......
    />
Duplicate this code to create the password block. You must change the android:id, the android:hint, and any constraints you've set. This will become relevant for our next step. 

To create a title block:
    <TextView
        android:id="@+id/loginscreen"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Sign In"
        ....
    />
This will create a title for the app. I've positioned this toward the top of the application. 

You can certainly add more than this to the sign in page, but this will create a general layout where the user must input a username, password, then tap the login button to progress. We must now add functionality and meaning to each of those sections. 

We can add functionality on the MainActivity.java file; this is where the MyLogin function comes into play. Begin by creating a public void function titled MyLogin. Next, inside the function, we would like to access the username and password that the user is giving. Import the android widgets EditText and View. Then create a temporary variable to retrieve the username and password from the android:id tag given. We would want to then convert that information into a string. Finally, insert a boolean variable called validation and set it to false. This will be used as a flag to check if the user's credentials are correct. The code should resemble:

    public  void myLogin(View view){
        EditText getUserName = (EditText) findViewById(R.id.username);
        EditText getPassword = (EditText) findViewById(R.id.password);

        String username = getUserName.getText().toString();
        String password = getPassword.getText().toString();

        boolean validation = false; 
    }

Include a statement that will check that the user has input the correct username and password (i.e it is not blank and it matches the correct answer. For this example, we will use 'Admin' as the username and password). If the username and password are correct, set validation to true. Create an additional statement that will produce a result when the flag is false (the username/password is incorrect). The else statement will be the section that will direct the user to the homepage when the information is correct. We essentially want to tell the program to open up a different file instead of remaining on the HomeActivity.java file.  This can be done by importing android.content.Intent. We would now want to include  

    Intent redirect = new Intent(MainActivity.this, HomeActivity.class);
    startActivity(redirect); 

 
Then end the myLogin function. This will now take you to a blank page when you run your app. You must edit your HomeActivity.java and activity_home.xml files to display items on your home page. Use some of the ideas described here to create a homepage and a logout button. You can end up with a final result similar to this:

![complete](https://github.com/n-edmond/WebMobile-Programming/blob/master/Mobile/ICP8/Documentation/complete.png)

## Summary and Lessons Learned
This ICP serves to introduce android studio and to create a simple app. The app will allow the user to log in, open a new page, and allow the user to log out. Android studio does allow for quite a bit of control and creativity for a developer and is a good learning tool for creating apps. 