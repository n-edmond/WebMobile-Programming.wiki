# Mobile Lesson 5:  Speach to Text and Text to Speech
This ICP covers the use of speech to text and text to speak functionalities. The usage of such capabilities can allow for information to be accessed by people with disabilities, provide safety precautions, and simplify applications for various users. 

## How to Use and Create Product
* [How to Use Product](#how-to-use-product)
* [How to Create Product](#how-to-create-product)
[Summary and Lessons Learned](#summary-and-lessons-learned)

## How to Use and Create Product

#### How to use Product
This application serves to demonstrate how to use Text-to-Speech capabilities and some simple uses that can be done for the user. This app is basic medical assistant app. The app begins on a basic home page, greeting the user with a Hello.

INSERT MAIN PAGE IMAGE HERE ADD HELLO SPEECH BUBBLE

The user then has the option to say Hello back. Once they Have done so, the app will ask for the user's name. The user may respond with "My name is", "My name's", or "I am". The program will then greet you by that name

INSERT IMAGE RESPONDING TO HELLO, ASKING NAME QUESTION, ANSWERING, RESPONSE

The app will then give a hint informing the user of the questions they may ask. The user can state to the app that "They are not feeling well", "They feel sick", or "They feel ill". The app will then respond asking for the user to describe their symptoms.

INSERT IMAGE STATING THEY FEEL ILL, INSERT IMAGE ASKING FOR SYMPTOMS

Once the user has provided their symptoms, they may then ask the program "What medication should they take" or "What medications are needed". The program will recognize the word medication and work from there. This program will list 3 possible medications based off symptoms.

INSERT IMAGE ASKING FOR MEDICINE, INSERT IMAGE PROVIDING MEDICINE CHOICES

Finally, the user may ask for the time. The app will then respond using 12hr notation with the current time in the user's time zone.

INSERT IMAGE ASKING FOR TIME, INSERT RESPONSE.

#### How to Create Product
Having the application recognize the user's speech and reply in turn requires a bit of set up.

    switch (status) {
            case TextToSpeech.SUCCESS: {
                int result = mTts.setLanguage(Locale.US);

                if (result == TextToSpeech.LANG_MISSING_DATA || result == TextToSpeech.LANG_NOT_SUPPORTED)
                    Toast.makeText(this, "English (US) not supported", Toast.LENGTH_SHORT).show();
                else
                    mTts.speak("Hello", TextToSpeech.QUEUE_ADD, null);
                break;
    }

The idea of creating the questions the program will ask require similar processes and it is very straightforward to do. The app will check for user statements, which can be saved as a variable. In my case, I have named the variable input. The developer will then need to check if the input is equivalent to or contains a certain word, what will the program respond to. The below code snippet is assuming that the user is stating that they are not feeling well, and what should be done. 

    if (input.contains("not feeling good") || input.contains("not feeling well")) {
            mTts.speak("I understand. Please describe your symptoms", TextToSpeech.QUEUE_FLUSH, null);
    }

this will allow the program to check for keywords and have the app speak back a response. This can be done using switch case, if-else statements, or functions.

## Summary and Lessons Learned
This ICP covered an interesting aspect of creating applications with Android. Understanding the concepts can allow for the creation of interesting and incredibly useful applications that are far more robust than the sample provided. I enjoyed the idea of this ICP and would not mind learning more about this. 
