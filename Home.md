# Welcome to the team9cs319 wiki!

This is going to serve as the immediate go to and tell all for the CS319 project. If you aren't sure about anything, this should serve as a resource and should hopefully serve to answer your questions. If you feel like there is a page that would be really helpful but hasn't been written yet or that has incorrect/incomplete information, don't be shy! Write it or edit it.

## The Project

As you all likely know, we have been assigned to project 3. The specifications for which can be found [here](https://drive.google.com/drive/u/0/folders/0B0YpzVdIXo5JRmtnMHdScUxxb0k). 

The project is fairly complicated and is going to touch on a lot of networking concepts and practices. The most important feature of this project is the successful, constant and controllable stream of data from an Android client. The next most important thing will be successfully storing this data to allow users to access it and developing the tools to display it.

The preliminary architecture for this project can be seen in this [photo](https://drive.google.com/drive/u/0/folders/0B0YpzVdIXo5JRmtnMHdScUxxb0k)... we should really update it later when we get the chance but it gets a fairly minimalistic solution for who this project.


## The Tools

### Linux

If you do not have a Linux machine, it is highly recommended you install it on your computer. You can do the work on a Mac or a Windows platform but it may be more work than it is worth when you have to install and run obscure project packages.

### Paho and Mosquitto
Professor Ahmed has already pointed us to the [Paho](http://www.eclipse.org/paho/) and [http://mosquitto.org/](Mosquitto) projects. Paho provides us with Android utilities that will allow us to publish data from an Android's acceleration sensor to an MQTT broker. And Mosquitto is going to serve as that broker. Both of these projects are standalone and we will only use their libraries to integrate with our code base. There will be wiki pages on how to set these up fairly soon.


If you want to install mosquitto on mac follow the following link http://www.xappsoftware.com/wordpress/2014/10/30/install-mosquitto-on-mac-os-x/
### Android
The wonderfully complicated-ish framework known as Android. Brush up on your understand of XML parsing, threading and Java. A basic tutorial can be found here if you never got your feet wet with Android before or CS210 was a long time ago [click here](https://developer.android.com/training/basics/firstapp/index.html). 

### Android Studio
This is the current IDE used by most Android developers. You can find the source code for the Paho sample app that compiles nicely with Gradle at [this hub](https://github.com/jeffprestes/AndroidMQTTDemo).

### Eclipse
I haven't tried running the apps through Eclipse yet but if anyone has and feels that it is a nice option, feel free to write about it here!

### MongoDB
MongoDB is a NoSQL database that stores data as a series of JSON objects rather than the traditional SQL model. You can find instrucations for installing it on Ubuntu [here](https://docs.mongodb.org/manual/tutorial/install-mongodb-on-ubuntu/).

### Flask (for now)
Flask is a lightweight Python based web server that can be used for both accessing our MongoDB and sending that data back to the user in a web app.

### Paho Python MQTT Client
This will serve as the workhorse to place data streamed from the MQTT broker and Android devices into our MongoDB. You can read more about it [here](https://eclipse.org/paho/clients/python/).

### AngularJS (*possibly*)
This is a client side framework which could be used for our webapp in the Flask server.

### d3.js (*possibly*)
This little guy is gorgeous http://d3js.org/. A bunch of beautiful and ready to deploy module to represent the data in our MongoDB graphically.


## TO-DOs:

There are some fairly big to-dos for this project. Some are more difficult than others but they are all significant

### Support SSL or TLS Encryption
We need to support SSL or TLS encryption of the data being streamed from our Android App to the MQTT broker.

### Create a JSON schema
This schema will serve as the universal structure for data being sent through our network

### Polish the wiki
Keep this place nice and up to date so people don't have to waste time looking for information else where.
