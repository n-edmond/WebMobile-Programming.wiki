# Mobile Lesson 5:  Speach to Text and Text to Speech
This ICP covers notification, calendarview, and publishing applications to Google Play Store. Doing so will require the creation of an APK which will be yours until it expires. A video demonstrating to create an APK can be found [here](https://www.youtube.com/watch?v=Z0qKLH0e3BQ&ab_channel=TechnicalCoding)

## How to Use and Create Product
* [How to Use Product](#how-to-use-product)
* [How to Create Product](#how-to-create-product)

[Summary and Lessons Learned](#summary-and-lessons-learned)

## How to Use and Create Product

#### How to use Product
This application serves to the use of calendarView, displaying/inserting events, and ability to publish to google play store. The user will begin on the main screen. There it will show a calendar with the current date highlighted. The user can then click to change the day, month, etc. 

![Main](https://github.com/n-edmond/WebMobile-Programming/blob/master/Mobile/ICP14/Documentation/Main.png)

Once the user selects a date, the text will change to indicate which day they have chosen

![Next](https://github.com/n-edmond/WebMobile-Programming/blob/master/Mobile/ICP14/Documentation/Next.png)

The user may then select the '+' button to add a new event. The event will already appear on the date the user has selected. They may then adjust the information as desired.

![Last](https://github.com/n-edmond/WebMobile-Programming/blob/master/Mobile/ICP14/Documentation/Last.png)

The app will then save the information to the calendar for future viewing. 

#### How to Create Product

This is a relatively simple project and the creation doesn't require much work. The developer may organize their .XML file however they please. To view the calendar, they must use CalendarView. This will allow them to set the size, shape, location, etc. of the calendar. Once they have their view created, the developer must focus on making it functional. 

The developer must access their calendarView id and a textView id. This can be accomplished using ```calendarView = findViewById(R.id.viewIdName);```. Once that information is retrieved, they can set the date by using ```getInstance().getTimeInMillis()```

        // Set initial date string in dateView
        final DateFormat df = DateFormat.getDateInstance(DateFormat.LONG);
        dateView.setText(df.format(calendarView.getDate()));

Once the textView (which I have named dateView) is capable of being saved, they must next account for changes in calendar date. By making user of the .setOnDatChangeListner, developers can adjust information based on the date that is selected by the user. From there, you can format the date and set the year, month, and day as desired. Set the saved info to dateView and this process is completed. 

       
        calendarView.setOnDateChangeListener(new CalendarView.OnDateChangeListener() {
            @Override
            public void onSelectedDayChange(@NonNull CalendarView view, int year, int month, int dayOfMonth) {
                Date date = new GregorianCalendar(year, month, dayOfMonth).getTime();
                YEAR = year; MONTH = month; DAY = dayOfMonth;

                dateView.setText(df.format(date));
            }
        });

Editing the event planner feature would require a bit of information from the previous section, particularly the Year, month, and day. An Intent must be used to begin the process. This will allow the google calendar to open up. The developer can then use .putExtra as needed for each column of the calendar. Sample code can be seen below:

    Intent intent = new Intent(Intent.ACTION_INSERT,
                    CalendarContract.Events.CONTENT_URI);
            // Add the calendar event details
            intent.putExtra(CalendarContract.Events.TITLE, "Name Your Event Here");
            intent.putExtra(CalendarContract.Events.DESCRIPTION,
                    "Learn Java Android Coding");
            intent.putExtra(CalendarContract.Events.EVENT_LOCATION,
                    "UMKC");
            Calendar startTime = Calendar.getInstance();
            startTime.set(YEAR, MONTH, DAY);
            intent.putExtra(CalendarContract.EXTRA_EVENT_BEGIN_TIME,
                    startTime.getTimeInMillis());
            intent.putExtra(CalendarContract.EXTRA_EVENT_ALL_DAY, true);
            // Use the Calendar app to add the new event.
            startActivity(intent);

This will allow functionality similar to the above. Design and further implementation are up to the developers. 

## Summary and Lessons Learned

This ICP covered, while basic, covered interesting aspects of event planning and calendar applications. The most important part of this section was the creation and use of APKs. This will allow the developer to publish their app on GooglePlay or continue the debugging process.  
