# Mobile Lesson 5:  Working with SQLite and Firebase
This ICP covers the use of databases and their information in an application. This section will use SQLite and Firebase for either application.  The integration of databases can allow for information to be easily stored and accessed for convenience and application functionality.   

## How to Use and Create Product
* [How to Use Product](#how-to-use-product)
  * [SQLite Employee App](#sqlite-employee-app)
  * [Firebase Login App](#firebase-login-app)
* [How to Create Product](#how-to-create-product)
  * SQLite
    * [Delete](#delete)
    * [Update](#update)
  * Firebase
    * [LogOut](#logout)
    * [Delete](#delete)

[Summary and Lessons Learned](#summary-and-lessons-learned)

### How to use Product
#### SQLite Employee App
This is a simple application with the purpose of identifying the uses of SQLite as a database for android applications. The user will see a home page that will allow them to chose between two buttons:  Employeer Activity or Employee Activity.

![SQLHome](https://github.com/n-edmond/WebMobile-Programming/blob/master/Mobile/ICP12/Documentation/SQLHome.png)

If the user chose Employeer Activity, they are directed to a new activity. There, it would ask the user to input the Employer name, a description, and a date founded. They can then save that information

![EmployerAct](https://github.com/n-edmond/WebMobile-Programming/blob/master/Mobile/ICP12/Documentation/EmployeerAct.png) ![EmployerActShow](https://github.com/n-edmond/WebMobile-Programming/blob/master/Mobile/ICP12/Documentation/EmployeerActShow.png)

The user can also use the search function, this would bring up results for the employer they've requested.

If the user chose Employee Activity, they are directed to a new activity. There,, it would ask the user to input the Employee name, birth date, a description, start date. The user then has the option to save that information. 

![EmployeeInfo](https://github.com/n-edmond/WebMobile-Programming/blob/master/Mobile/ICP12/Documentation/EmployeeInfo.png) 

The user can also use the search function, this would bring up results for the employee they've requested.

![SearchResults](https://github.com/n-edmond/WebMobile-Programming/blob/master/Mobile/ICP12/Documentation/SearchResults.png)

The user can update the employee information using the update button. The user would input the changes they want to make then select update.

![SQLUpdate](https://github.com/n-edmond/WebMobile-Programming/blob/master/Mobile/ICP12/Documentation/SQLUpdate.png)

The user may also delete employee information using the delete button. The user would input the employee info they would like to delete, then select delete.

![SQLDelete](https://github.com/n-edmond/WebMobile-Programming/blob/master/Mobile/ICP12/Documentation/SQLDelete.png)

#### Firebase Login App

This is a basic application with the purpose of identifying the uses of Firebase as a database for android applications. The user will see a home page displaying SIGN IN or SIGN UP. Selecting SIGN in will display log in, registration, and forgot password options

![Home](https://github.com/n-edmond/WebMobile-Programming/blob/master/Mobile/ICP12/Documentation/Home.png)

If the user has forgotten their passowrd, they will be directed to a new activity. It will then request that they provide their email with the goal of emailing password reset instructions.

![forgotPassword](https://github.com/n-edmond/WebMobile-Programming/blob/master/Mobile/ICP12/Documentation/forgotPassword.png) ![email](https://github.com/n-edmond/WebMobile-Programming/blob/master/Mobile/ICP12/Documentation/email.png)

If the user selects SIGN UP or registration from the SIGN IN page, they will be directed to a new activity. It will display a form for the user to fill out so they may create an account. 

![ClickRegister](https://github.com/n-edmond/WebMobile-Programming/blob/master/Mobile/ICP12/Documentation/ClickRegister.png) ![createAccount](https://github.com/n-edmond/WebMobile-Programming/blob/master/Mobile/ICP12/Documentation/createAccount.png) ![addedToFirebase](https://github.com/n-edmond/WebMobile-Programming/blob/master/Mobile/ICP12/Documentation/addedToFirebase.png)

Once the user has actually signed into their account, they will see a new page. It will allow them to enter a name and a phone number. The user can then save the data. Once the user has input data, they have the option to update if desired. 

![signIn](https://github.com/n-edmond/WebMobile-Programming/blob/master/Mobile/ICP12/Documentation/signIn.png) ![saveInfo](https://github.com/n-edmond/WebMobile-Programming/blob/master/Mobile/ICP12/Documentation/saveInfo.png) ![updateInfo](https://github.com/n-edmond/WebMobile-Programming/blob/master/Mobile/ICP12/Documentation/updateInfo.png)

The user could also delete their account. This will remove their account entirely from the system.

![AreYouSure](https://github.com/n-edmond/WebMobile-Programming/blob/master/Mobile/ICP12/Documentation/AreYouSure.png) ![DelPage](https://github.com/n-edmond/WebMobile-Programming/blob/master/Mobile/ICP12/Documentation/DelPage.png) ![AccountDel](https://github.com/n-edmond/WebMobile-Programming/blob/master/Mobile/ICP12/Documentation/AccountDel.png)

Finally, the user can log out. This will direct them back to the sign in page.

![LogOut](https://github.com/n-edmond/WebMobile-Programming/blob/master/Mobile/ICP12/Documentation/LogOut.png) ![Home](https://github.com/n-edmond/WebMobile-Programming/blob/master/Mobile/ICP12/Documentation/Home.png)

### How to use Product
#### SQLite

This assignment was provided source code to start with. The main abilities being implemented here would be the delete and update functionality. 

##### Delete
Deleting information from a database using SQLite is a pretty straightforward bit of code. An object must be created to connect to the database. This can be accomplished using the SQLiteDatabse method. This can be accomplished using the format```SQLiteDatabase database = new SampleDBSQLiteHelper(this).getReadableDatabase()```. You may then use the object you created to delete requeted information. This can be done using ```database.delete(SampleDBContract.Employee.TABLE_NAME, SampleDBContract.Employee.COLUMN_FIRSTNAME + "='" + username + "'",null)```. This will remove the given information from the table. 

##### Update
Updating the information provided by the user is a more involved process. An object to connect to the database is required in addition to an object that will access the information saved on the database. We can create object holding that information using ```ContentValues values = new ContentValues()```.  Afterward, we can make use of .put() to update the database with new inputs. For example, we can update the description section using by using ```values.put(SampleDBContract.Employee.COLUMN_LASTNAME, binding.lastnameEditText.getText().toString())```. This would be implemented as needed for the other columns.     
From there you can begin updating the information and saving it to the data base. 

        database.update(SampleDBContract.Employee.TABLE_NAME, values, "_id="+id, null);

        //gives notification that update has been done
        Log.i("THIS IS ID",Integer.toString(id));
        Toast.makeText(EmployeeActivity.this, "The record has been updated for " + fname + "ID " + id , Toast.LENGTH_LONG).show();
        readFromDB();

#### Firebase

This assignment was provided source code to start with. The main abilities being implemented here would be the delete and log out functionality. 

##### Delete
Deleting information from Firebase is pretty involved if you would like the user to be notified and for the interface to look appealing. The user's current information must be accessed which can be accomplished using ``` firebaseUser = firebaseAuth.getCurrentUser()```. From there the ```firebaseUser.delete().addOnCompleteListener(new OnCompleteListener<Void>() {})``` to remove it from Firebase. Further instructions on how to do so  in a appealing manner can be found [here](https://firebase.google.com/docs/auth/android/manage-users)

##### Logout

Creating the log out functionality is very straight forward. Intents would need to be used to redirect the activity back to the sign in page. This can be accomplished using the code below:

    Intent intent = new Intent ( HomeActivity.this, LoginActivity.class);
    intent.addFlags(Intent.FLAG_ACTIVITY_CLEAR_TOP);
    intent.addFlags(Intent.FLAG_ACTIVITY_CLEAR_TASK);
    startActivity(intent);

this can be created using a function or an onClickListener. It purely preference. 

### Summary and Lessons Learned

This assignment proved how useful databases can be for managing information and making an application functional. As has already been shown, this information is very important, especially for the creation of applications that will use a log in feature. 