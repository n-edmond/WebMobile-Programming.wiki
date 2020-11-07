# Mobile_Lesson3: Earthquake Information Application for Android

This ICP mainly covers gathering information such as fetching JSON data from APIs, parsing the JSON data, handling errors, using the Async Task Class. It also makes use of the layout ListView. 

[How to Use and Create Product](#how-to-use-and-create-product)
* [How to Use Product](#how-to-use-product)
* [How to Create Product](#how-to-create-product)

[Summary and Lessons Learned](#summary-and-lessons-learned)

## How to Use and Create Product

#### How to use Product
This product can be very beneficial to disaster support teams or civilians. It is relatively simple to use. The application will display earthquakes that have recently occurred.

![Home](https://github.com/n-edmond/WebMobile-Programming/blob/master/Mobile/ICP10/Documentation/Home.png)

The user can then click any of the items listed and it will request the browser you'd like to use.

![chrome](https://github.com/n-edmond/WebMobile-Programming/blob/master/Mobile/ICP10/Documentation/chrome.png)

Once you've chosen your browser, it will then take you to a webpage via a new activity, which will display more information about the earthquake. 

![website](https://github.com/n-edmond/WebMobile-Programming/blob/master/Mobile/ICP10/Documentation/website.png)

#### How to Create Product
To create this product, we do need to have an understanding of using API's and obtaining information from them. Much of this program included starter code so this wiki will cover the more important aspects of making the information viewable to the user. For this code to work, you must include in the manifest ```<uses-permission android:name="android.permission.INTERNET"/>```. 

Editing the QueryUtil.java file, we need to add the capability to create a new url, retrieve info from it and save it as a JSONstring, then parse the string to retrieve required information. 

We first need to create a new url object. This will save the 'human readable' version of the url address. ```url = new URL (requestUrl)//url object```. Once the url object is created, we need to connect to the url and create a get request. You must use the HttpUrlConnection instance to begin connecting the created url object to the given website link. Once you've created the connection, you would need to make the get request, then connect. This can be done using ```url_connect.setRequestMethod("GET")//get request``` and ```url_connect.connect()//connecting url```. A full list of instances/methods can be found [here](docs.oracle.com/javase/8/docs/api/java/net/HttpURLConnection.html)

Next, we would need to read from the url and save the data. Using the openStream method, we can retrieve the contents from the url. This can be done similiar to below:

    InputStream in = url_connect.getInputStream();//retrieves input stream.
      if (in != null){
                    InputStreamReader inputStreamReader = new InputStreamReader(in);
                    BufferedReader reader = new BufferedReader(inputStreamReader);
                    System.out.println("Output");
                    String line = reader.readLine();

Using this, we would need to save the information to a string. This can be done via concatenation.

We then would need to parse the string we've created and extract desired values. We can do this by using JSONObject class. Doing so, we can create a JSON ojbect that we can use to store information similar to below:

    JSONObject eqinfo  = new JSONObject(String.valueOf(output));
    JSONArray myinfo = eqinfo.getJSONArray("features") //accesses this array of the API

We would then need to create objects that will access the information we are looking for. The getJSONObject method will allow you to return a JSON object. the getString method will return a string from the specified key. We can change the get method based off what data type the key is. For example, if we need to access a decimal value, we can use the getDouble method. Some sample code is provided below:

    JSONObject properties = currentEQ.getJSONObject("properties");
    double mag = properties.getDouble("mag");//earthquake magnitured

The final product should resemble:

![complete](https://github.com/n-edmond/WebMobile-Programming/blob/master/Mobile/ICP10/Documentation/complete.png)

## Summary and Lessons Learned
Covering APIs is an important aspect of creating applications. It provides a useful way of retrieving data to help create a user friendly application that is appealing to look at.  Mastering this could make for much easier data retrieval and the creation of apps such as this.