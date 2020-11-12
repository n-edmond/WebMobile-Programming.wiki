# Mobile Lesson 4: Accessing the hardware components of the Android system
This ICP covers accessing different components of an Android device, particularly the camera, maps, files, and audio player.  The integration of the devices' hardware can make for a very robust application.  

[How to Use and Create Product](#how-to-use-and-create-product)
* [How to Use Product](#how-to-use-product)
* [How to Create Product](#how-to-create-product)

[Summary and Lessons Learned](#summary-and-lessons-learned)

## How to Use and Create Product

#### How to use Product
This is a very basic application that serves as a way of showing how to access the devices' hardware. The user will see a main page:

INSERT MAIN PAGE

Clicking the Locate Me tab will bring the user to a new activity. There, they will see a marker identifying where they are. 

INSERT HOMECLICK INSERT LOCATION CLICK

Clicking the Take Photo tab will bring the user to a new activity. There, it will access the device's camera and allow the user to take a photo. The picture is then saved and displayed to the user. The user can cancel the photo or keep it.

INSERT PHOTO KEEP HERE 

Clicking the Record tab will bring the user to a new activity. There, the user will see 2 buttons. Clicking the Start Recording button will begin recording the user and change the button name to Stop Recording. After making the recording, the user can select the Play Recording button. This will play back the recording the user just made and change the button name to Stop Playback.

INSERT RECORD, BUTTON PAGE

Clicking the Storage tab will bring the user to a new activity. There, the user will see the option to type a text, save, and open a file. If the user inserts a word then saves it, the words will disappear. Clicking the Open button will display the word. If the user adds another word, it will be concatenated onto the words already saved. 

INSERT IMAGES OF STORAGE

#### How to create Product

MANIFEST

       <uses-permission android:name="android.permission.INTERNET"/> <!--must be added-->
       <uses-permission android:name="android.permission.RECORD_AUDIO" />
       <uses-permission android:name="android.permission.CAMERA" />
       <uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />
       <uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
       <uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />

INSTRUCTIONS IF USING A EMULATOR

LOCATION CODE

    userCurrentLocation.requestLocationUpdates(LocationManager.GPS_PROVIDER,
                    0, 0, userCurrentLocationListener);
            latitude = userCurrentLocation
                    .getLastKnownLocation(LocationManager.GPS_PROVIDER).getLatitude();
            longitude = userCurrentLocation
                    .getLastKnownLocation(LocationManager.GPS_PROVIDER).getLongitude();
    userCurrentLocationCoordinates = new LatLng(latitude, longitude);

PHOTO CODE

      if(ContextCompat.checkSelfPermission(this, Manifest.permission.CAMERA) != PackageManager.PERMISSION_GRANTED){
            ActivityCompat.requestPermissions(this, new String[]{
                    Manifest.permission.CAMERA}, 100);
        }
        btOpen.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View view) {
                Intent cameraIntent = new Intent(MediaStore.ACTION_IMAGE_CAPTURE);
                startActivityForResult(cameraIntent, 100);

            }
        });
      }
    @Override
    protected void onActivityResult(int requestCode, int resultCode, Intent data) {
        super.onActivityResult(requestCode, resultCode, data);
        if (requestCode == 100) {
            Bitmap photo = (Bitmap) data.getExtras().get("data");
    userImage.setImageBitmap(photo);

SAVE FILE 
    FileOutputStream oStream;

        try {
            oStream = openFileOutput(FILENAME, Context.MODE_APPEND);
            oStream.write(txt_content.getText().toString().getBytes());
            oStream.close();
        } catch (Exception e) {
            e.printStackTrace();
            throw e;
        }

RECORDING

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

DISPLAY FILE
    FileInputStream inStream;
        StringBuilder stringbuilt = new StringBuilder();


        inStream = openFileInput(FILENAME);
        InputStreamReader inputStreamReader = new InputStreamReader(inStream);
        BufferedReader bufferedReader = new BufferedReader(inputStreamReader);
        String line = "";

        while ((line = bufferedReader.readLine()) != null){
                stringbuilt.append(line);
        }

        inStream.close();
        contenttoDisplay.setText(stringbuilt);
        contenttoDisplay.setVisibility(View.VISIBLE);



## Summary and Lessons Learned
This ICP was a good opportunity to dive into accessing hardware from the device. Understanding the concepts and how to achieve desired results can create an application that is intricate and meets the needs of the user.

 