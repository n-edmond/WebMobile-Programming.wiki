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

INSERT HOME IMAGE HERE

If the user chose Employeer Activity, they are directed to a new activity. There, it would ask the user to input the Employer name, a description, and a date founded. They can then save that information

INSERT EMPLOYEER ACTIVITY, INSERT INFORMATOIN TYPED IN, INSERT IMAGE OF SAVED DATA.

The user can also use the search function, this would bring up results for the employer they've requested.

INSERT SEARCH IMAGE

If the user chose Employee Activity, they are directed to a new activity. There,, it would ask the user to input the Employee name, birth date, a description, start date. The user then has the option to save that information. 

INSERT EMPLOYEE ACTIVITY, INSERT INFO TYPED IN, INSERT IMAGE OF SAVED DATA.

The user can also use the search function, this would bring up results for the employeE they've requested.

INSERT SEARCH IMAGE

The user can update the employee information using the update button. The user would input the changes they want to make then select update.

INSERT INFO TYPED, INSERT UPDATE PICTURE

The user may also delete employee information using the delete button. The user would input the employee info they would like to delete, then select delete.

INSERT INFO TYPED, INSERT DELETE PICTURE

#### Firebase Login App

This is a basic application with the purpose of identifying the uses of Firebase as a database for android applications. The user will see a home page displaying SIGN IN or SIGN UP. Selecting SIGN in will display log in, registration, and forgot password options

INSERT IMAGE OF HOME PAGE 

If the user has forgotten their passowrd, they will be directed to a new activity. It will then request that they provide their email with the goal of emailing password reset instructions.

INSERT FORGOT PASSWORD IMAGE HERE

If the user selects SIGN UP or registration from the SIGN IN page, they will be directed to a new activity. It will display a form for the user to fill out so they may create an account. 

INSERT IMAGE OF SIGN UP HERE

Once the user has actually signed into their account, they will see a new page. It will allow them to enter a name and a phone number.

INSERT LOGGED IN IMAGE

The user can then save the data.

INSERT SAVED DATA IMAGE

The user could also delete the data. This will remove the name and phone number from the system.

INSERT REMOVED IMAGE

Finally, the user can log out. This will direct them back to the sign in page.

INSERT LOG OUT IMAGES

### How to use Product
#### SQLite

This assignment was provided source code to start with. The main abilities being implemented here would be the delete and update functionality. 

##### Delete
Deleting information from a database using SQLite is a pretty straightforward bit of code. An object must be created to connect to the database. This can be accomplished using the SQLiteDatabse method. This can be accomplished using the format```SQLiteDatabase database = new SampleDBSQLiteHelper(this).getReadableDatabase()```. You may then use the object you created to delete requeted information. This can be done using ```database.delete(SampleDBContract.Employee.TABLE_NAME, SampleDBContract.Employee.COLUMN_FIRSTNAME + "='" + username + "'",null)```. This will remove the given information from the table. 

##### Update
Updating the information provided by the user is a more involved process. An object to connect to the database is required in addition to an object that will access the information saved on the database. We can create object holding that information using ```ContentValues values = new ContentValues()```.  Afterward, we can make use of .put() to update the database with new inputs. For example, we can update the description section using by using ```values.put(SampleDBContract.Employee.COLUMN_LASTNAME, binding.lastnameEditText.getText().toString())```. This would be implemented as needed for the other columns.     
From there you can begin updating the information and saving it to the data base. 

        //updating info here
        String update = SampleDBContract.Employee.COLUMN_FIRSTNAME + "='" + username + "'";
        database.update(SampleDBContract.Employee.TABLE_NAME,values ,update,null);

#### Firebase

This assignment was provided source code to start with. The main abilities being implemented here would be the delete and log out functionality. 

##### Delete
Deleting information from Firebase is straightforward. By making use of the .removeValue() function, we can delete the items based of the given child. For example, if you wished to remove the name from the database, you can use ```mFirebaseDatabase.child(userId).child("name").removeValue()```. The developer may decided to add additional functionality or error handling at this point. 

##### Logout

Creating the log out functionality is very straight forward. Intents would need to be used to redirect the activity back to the sign in page. This can be accomplished using the code below:

    Intent intent = new Intent ( HomeActivity.this, LoginActivity.class);
    startActivity(intent);

this can be created using a function or an onClickListener. It purely preference. 

### Summary and Lessons Learned

This assignment proved how useful databases can be for managing information and making an application functional. As has already been shown, this information is very important, especially for the creation of applications that will use a log in feature. 