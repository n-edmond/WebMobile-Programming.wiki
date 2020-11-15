# Mobile Lesson 4: Accessing the hardware components of the Android system
This ICP covers accessing different components of an Android device, particularly the camera, maps, files, and audio player.  The integration of the devices' hardware can make for a very robust application.  

[How to Use and Create Product](#how-to-use-and-create-product)
* [How to Use Product](#how-to-use-product)
* [How to Create Product](#how-to-create-product)
    * [Manifest](#manifest)
    * [Instructions if using an emulator](#instructions-if-using-an-emulator)
    * [Location](#location)
    * [Photo](#photo)
    * [Save File](#save-file)
    * [Recording](#recording)

[Summary and Lessons Learned](#summary-and-lessons-learned)

## How to Use and Create Product

#### How to use Product
This is a very basic application that serves as a way of showing how to access the devices' hardware. The user will see a main page:

![Home](https://github.com/n-edmond/WebMobile-Programming/blob/master/Mobile/ICP11/Documentation/Home.png)

Clicking the Locate Me tab will bring the user to a new activity. There, they will see a marker identifying where they are. 

![Location](https://github.com/n-edmond/WebMobile-Programming/blob/master/Mobile/ICP11/Documentation/Location.png)

Clicking the Take Photo tab will bring the user to a new activity. There, it will access the device's camera and allow the user to take a photo. The picture is then saved and displayed to the user. The user can cancel the photo or keep it.

![picTaken](https://github.com/n-edmond/WebMobile-Programming/blob/master/Mobile/ICP11/Documentation/picTaken.png)

Clicking the Record tab will bring the user to a new activity. There, the user will see 2 buttons. Clicking the Start Recording button will begin recording the user and change the button name to Stop Recording. After making the recording, the user can select the Play Recording button. This will play back the recording the user just made and change the button name to Stop Playback.

![AskRecord](https://github.com/n-edmond/WebMobile-Programming/blob/master/Mobile/ICP11/Documentation/AskRecord.png) ![record](https://github.com/n-edmond/WebMobile-Programming/blob/master/Mobile/ICP11/Documentation/record.png) ![start](https://github.com/n-edmond/WebMobile-Programming/blob/master/Mobile/ICP11/Documentation/start.png)

Clicking the Storage tab will bring the user to a new activity. There, the user will see the option to type a text, save, and open a file. If the user inserts a word then saves it, the words will disappear. Clicking the Open button will display the word. If the user adds another word, it will be concatenated onto the words already saved. 

![storage1](https://github.com/n-edmond/WebMobile-Programming/blob/master/Mobile/ICP11/Documentation/storage1.png) ![storage2](https://github.com/n-edmond/WebMobile-Programming/blob/master/Mobile/ICP11/Documentation/storage2.png) ![storage3](https://github.com/n-edmond/WebMobile-Programming/blob/master/Mobile/ICP11/Documentation/storage3.png)

#### How to create Product

MANIFEST
To begin accessing the hardware on your device, you must specify the permissions to access. The following permissions should be added to your manifest:

       <uses-permission android:name="android.permission.INTERNET"/> <!--must be added-->
       <uses-permission android:name="android.permission.RECORD_AUDIO" /> <!--will allow recording-->
       <uses-permission android:name="android.permission.CAMERA" /> <!--will allow camera access-->
       <uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" /> <!--used to access location-->
       <uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" /> <!--used to access location-->
       <uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" /> <!--used to access storage-->

###### INSTRUCTIONS IF USING A EMULATOR

This particular assignment would be done easier if you own an android device. The emulator has difficulty accessing hardware properly. If using an emulator, there are many issued you can experience. To help mitigate these issues, you must be sure to turn on [microphone capabilities](https://stackoverflow.com/questions/5254994/can-the-android-emulator-record-and-play-back-audio-using-pc-hardware#:~:text=While%20the%20emulator%20is%20opened,microphone%20uses%20host%20audio%20input%22.), turn on the [webcamera to allow photos](https://stackoverflow.com/questions/2884620/using-camera-in-the-android-emulator), and allow [locations to be accessed](https://stackoverflow.com/questions/2279647/how-to-emulate-gps-location-in-the-android-emulator). Note that if using the emulator, the sound quality of the recording you make will be poor. This does not indicate that the code written was done poorly, it is just an issue with the emulator. 

###### LOCATION

Using the classes in the android location package, we can access the users last known location. We need to use LatLng to create an object that will represent the longitude/latitude coordinates. General formatting for doing so is ```LatLng name_your_variable = null```. Using the object you just created, you can requestLocationUpdates, there setting the longitude and latitude. You then set your retrieved information to the created variable. A code snippet is provided below. Note that userCurrentLocation is the name of the LatLng object.


    userCurrentLocation.requestLocationUpdates(LocationManager.GPS_PROVIDER,
                    0, 0, userCurrentLocationListener);
            latitude = userCurrentLocation
                    .getLastKnownLocation(LocationManager.GPS_PROVIDER).getLatitude();
            longitude = userCurrentLocation
                    .getLastKnownLocation(LocationManager.GPS_PROVIDER).getLongitude();
    userCurrentLocationCoordinates = new LatLng(latitude, longitude);
    ........

###### PHOTO

To make use of the camera on the device, permissions to access the camera must be verified. If permissions have not been granted, you should then request then set the permissions. A conditional statement like below will allow you to do this:

    if(ContextCompat.checkSelfPermission(this, Manifest.permission.CAMERA) != PackageManager.PERMISSION_GRANTED){
            ActivityCompat.requestPermissions(this, new String[]{
                    Manifest.permission.CAMERA}, 100);
    }


Accessing the camera requires the use of an Intent. This would allow you to capture the image the camera produces. Creating the camera intent is similar to how other intents have been used, however, it will make use of the MediaStore method similar to below:

     Intent cameraIntent = new Intent(MediaStore.ACTION_IMAGE_CAPTURE);
     startActivityForResult(cameraIntent, 100);

Once you've done that, you would need to indicate what happens for the activity you just started. Essentially, you need to tell your program to get the image if the camera connection is successful and save the data. 

    @Override
    protected void onActivityResult(int requestCode, int resultCode, Intent data) {
        super.onActivityResult(requestCode, resultCode, data);
        if (requestCode == 100) {
            Bitmap photo = (Bitmap) data.getExtras().get("data");
    userImage.setImageBitmap(photo);


###### SAVE FILE
 
Saving and accessing a file are pretty similar. To save a file, we would need to make use of the FileOutPutStream method. Doing so will allow you to create an object that you can use to access the given file. Once youve done that, you can request that the created object openfileOutput() and write() to file. You will have to ensure that you close the file. Sample output is provided below. This is for saving the information the user provides:
    FileOutputStream oStream;

        try {
            oStream = openFileOutput(FILENAME, Context.MODE_APPEND);
            oStream.write(txt_content.getText().toString().getBytes());
            oStream.close();
        } catch (Exception e) {
            e.printStackTrace();
            throw e;
        }
You can apply the same general concepts to make the saved information appear to the user with the FileInputStream method. 

###### RECORDING

Making a recording on the device is relatively straight-forward. The use of MediaRecorder() is required and allows access to recording and playing audio. Once you have created a variable that will hold that function, you will need to set the audio, output format, output file, and audio encorder for that variable. Prepare the variable you've created, then start it. Formatting should look resemble:

        mRecorder = new MediaRecorder();
        mRecorder.setAudioSource(MediaRecorder.AudioSource.MIC);
        mRecorder.setOutputFormat(MediaRecorder.OutputFormat.THREE_GPP);
        mRecorder.setOutputFile(mFileName);
        mRecorder.setAudioEncoder(MediaRecorder.AudioEncoder.AMR_NB);

        try {
            mRecorder.prepare();
        } catch (IOException e) {
            Log.e(LOG_TAG, "prepare() failed");
        }

        mRecorder.start();
    }


## Summary and Lessons Learned
This ICP was a good opportunity to dive into accessing hardware from the device. Understanding the concepts and how to achieve desired results can create an application that is intricate and meets the needs of the user.

 