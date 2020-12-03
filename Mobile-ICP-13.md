# Mobile Lesson 5:  Speach to Text and Text to Speech
This ICP covers the use of speech to text and text to speak functionalities. The usage of such capabilities can allow for information to be accessed by people with disabilities, provide safety precautions, and simplify applications for various users. 

## How to Use and Create Product
* [How to Use Product](#how-to-use-product)
* [How to Create Product](#how-to-create-product)

[Summary and Lessons Learned](#summary-and-lessons-learned)

## How to Use and Create Product

#### How to use Product
This application serves to demonstrate how to use Text-to-Speech capabilities and some simple uses that can be done for the user. This app is basic medical assistant app. The app begins on a basic home page, greeting the user with a Hello.

![Home](https://github.com/n-edmond/WebMobile-Programming/blob/master/Mobile/ICP13/Documentation/Home.png)

The user then has the option to say Hello back. Once they Have done so, the app will ask for the user's name. The user may respond with "My name is", "My name's", or "I am". The program will then greet you by that name then provide hints informing the user of questions they may ask. 

![greeting](https://github.com/n-edmond/WebMobile-Programming/blob/master/Mobile/ICP13/Documentation/greeting.png) ![Hello_whatcanyouask](https://github.com/n-edmond/WebMobile-Programming/blob/master/Mobile/ICP13/Documentation/Hello_whatcanyouask.png)

The user can state to the app that "They are not feeling well", "They feel sick", or "They feel ill". The app will then respond asking for the user to describe their symptoms. Once the user has provided their symptoms, the app will then state they should speak with a professional and an assumption.

![symptom1](https://github.com/n-edmond/WebMobile-Programming/blob/master/Mobile/ICP13/Documentation/symptom1.png) ![symptom2](https://github.com/n-edmond/WebMobile-Programming/blob/master/Mobile/ICP13/Documentation/symptom2.png)

Once the user has provided their symptoms, they may then ask the program "What medication should they take" or "What medications are needed". The program will recognize the word medication and work from there. This program will state what may be wrong and medication.

![medication](https://github.com/n-edmond/WebMobile-Programming/blob/master/Mobile/ICP13/Documentation/medication.png)

Finally, the user may ask for the time. The app will then respond using 12hr notation with the current time in the user's time zone.

![time](https://github.com/n-edmond/WebMobile-Programming/blob/master/Mobile/ICP13/Documentation/time.png)

If the user asks anything aside from those questions, the app will inform them they do not recognize the statement. 

![recognize](https://github.com/n-edmond/WebMobile-Programming/blob/master/Mobile/ICP13/Documentation/recgonize.png)

#### How to Create Product
Having the application recognize the user's speech and reply in turn requires a bit of set up. We must first set up an object that will allow us to access text-to-speech functionality. This an be accomplished using the code ```mTts = new TextToSpeech(this, this)```, where the first this would refer to the context of the app and the second this would refer to the OnItLister. Once you've done this, you need to begin accepting voice input. 

        Intent intent = new Intent(RecognizerIntent.ACTION_RECOGNIZE_SPEECH);//begin intent for recognizing
        intent.putExtra(RecognizerIntent.EXTRA_LANGUAGE_MODEL, RecognizerIntent.LANGUAGE_MODEL_FREE_FORM);//recgonizes what user will say
        intent.putExtra(RecognizerIntent.EXTRA_LANGUAGE, Locale.getDefault());
        intent.putExtra(RecognizerIntent.EXTRA_PROMPT, "Hello, How may I help you?");//gives hint for how to begin
        try {
            startActivityForResult(intent, REQ_CODE_SPEECH_INPUT);
        } catch (ActivityNotFoundException a) {
            Toast.makeText(this, "Activity not found", Toast.LENGTH_SHORT).show();//error handling
        }

The developer may then begin the checks to ensure that the setup has worked correctly. 

    switch (status) {
            case TextToSpeech.SUCCESS: {
                int result = mTts.setLanguage(Locale.US);

                if (result == TextToSpeech.LANG_MISSING_DATA || result == TextToSpeech.LANG_NOT_SUPPORTED)
                    Toast.makeText(this, "English (US) not supported", Toast.LENGTH_SHORT).show();
                else
                    mTts.speak("Hello", TextToSpeech.QUEUE_ADD, null);
                break;
    }

From there you may begin setting up what you would like the app to do once the program begins. 

    protected void onActivityResult(int requestCode, int resultCode, Intent data) {
        super.onActivityResult(requestCode, resultCode, data);

        if (requestCode == REQ_CODE_SPEECH_INPUT) {
            if (resultCode == RESULT_OK && null != data) {
                ArrayList<String> result = data.getStringArrayListExtra(RecognizerIntent.EXTRA_RESULTS);
                mVoiceInputTv.setText(result.get(0));

You may now begin determining what you would like the user to ask and how to respond. 

The idea of creating the questions the program will ask require similar processes and it is very straightforward to do. The app will check for user statements, which can be saved as a variable. In my case, I have named the variable input. The developer will then need to check if the input is equivalent to or contains a certain word, what will the program respond to. The below code snippet is assuming that the user is stating that they are not feeling well, and what should be done. 

    if (input.contains("not feeling good") || input.contains("not feeling well")) {
            mTts.speak("I understand. Please describe your symptoms", TextToSpeech.QUEUE_FLUSH, null);
    }

this will allow the program to check for keywords and have the app speak back a response. This can be done using switch case, if-else statements, or functions.

## Summary and Lessons Learned
This ICP covered an interesting aspect of creating applications with Android. Understanding the concepts can allow for the creation of interesting and incredibly useful applications that are far more robust than the sample provided. I enjoyed the idea of this ICP and would not mind learning more about this. 
