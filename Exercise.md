1. Preparation

1.1 Get board and sensors
Host instructor will hand you a kit containing all the parts, check the list of contents. The Wio Node device box should have a "device name" on it, for example, dev-803. (Note: in the video, we used serial number D2D117, we changed it to dev-[Seq#] format, so it is easier to find device).

1.2 Download Wio App
We use a Wio App to set up sensors on devices. You can download the app for iPhone, in Apple Store, search for "wio link". And for Android phone, in Google Play store, search for "wio".
 
![](https://github.com/benscott1994/UKOUGIoT/blob/master/Picture1.png)

1.3 Login to Wio App
We will use a common event account, where we register all Wio Node boards there. Host instructor will let you know the account and password to login.

![](https://github.com/benscott1994/UKOUGIoT/blob/master/Picturwe1.png)
 
On your Wio Node device box, it should have a "device name" with sequence number, such as dev-803, and try to find your device with that name from the list in the Wio App. For example, if you have a box with dev-3103, then the first device on the list is yours.


2. Connect light sensor and buzzer

Check out this Exercise #2 Video if you need help with details.


2.0 Power Wio Node using micro-USB cable

After a while, refresh the device list in Wio App, and you should see your device in Wio App to show "online" state.


2.1 Connect sensors to board

Please connect Light sensor and buzzer to Wio board, as shown in this diagram:

![](https://github.com/benscott1994/UKOUGIoT/blob/master/Picture1w.png)
 
Note that we connect Light Sensor (aka Luminance Sensor) to right-hand size of port which is an analog port, and Buzzer (aka Speaker) to left-hand size digital port.


2.2 Connect sensor in Wio App
In the Wio App, we need to connect Light Sensor (aka Luminance Sensor) and Buzzer (aka Speaker) to reflect exactly how you connected them physically at step 2.1.

![](https://github.com/benscott1994/UKOUGIoT/blob/master/Screen%20Shot%202018-11-30%20at%2014.49.57.png)
 
This tells Wio server how the device and sensors are connected, so that Wio server can produce corresponding firmware for your Wio Node.


2.3 Update firmware
Whenever you change the sensors in Wio App at step 2.2, it will show the button Update Firmware in red color. You need to click that button, to trigger Wio server to update device firmware over the air.


2.4 Go to API page
Using either View API button or menu item to get to API page. Look at the API page details, and you will find various APIs to interact light sensor and buzzer. You can interact with sensors on the board, by using the API calls.

![](https://github.com/benscott1994/UKOUGIoT/blob/master/Picture1e.png)
 
2.5 Read light sensor data
Refer the picture diagram at Step 2.4 above, look for luminance API in your Wio App View APIpage and perform a read on light sensor by clicking "GET" button.


2.6 Play a sound on buzzer
Refer the picture diagram at Step 2.4 above, look for sound_ms API, and produce a buzzer sound by giving sound frequency and duration and clicking "POST" button.


2.7 summary of what you just did for this exercise
You just used Wio App and its API page to interact with sensors and buzzer on the Wio Node board. So far, no programming needed. In Exercise #3 below, we will write Java program invoking those API through library calls.


3.	Import the Eclipse Package from the memory stick into your IDE of choice.


4.	Check configuration 
4.1.	You need to have an access_token for running the program to access the board and connected sensors. Go to folder ‘OracleWioIoT-tgfordublin’, open wioConfig.json file.

"location" : "https://us.wio.seeed.io/", 	
"access_token" : "<Found in the API section of your WIO Board profile>"

Please verify location is set to the default Wio server, and change access_token to match with the token in your Wio App. Refer the API page in your Wio App, for example: 

![](https://github.com/benscott1994/UKOUGIoT_JAVA/blob/master/x.png)

5.	Your specific security provision file needs to be located in the root folder of program package. This is on the memory stick provided to you.

![](https://github.com/benscott1994/UKOUGIoT_JAVA/blob/master/xx.png)

6.	Complete the Java program to be able to read the light sensor and make the buzzer sound.
6.1.	From the USB – take the relevant collateral
6.1.1.	JDeveloper/Eclipse (No need to take this if you already have it along with Maven)
6.1.1.1.	Linux
6.1.1.2.	Windows
6.1.1.3.	Mac
6.1.2.	JDK 1.8
6.1.2.1.	Linux
6.1.2.2.	Windows
6.1.2.3.	Mac
6.1.3.	OracleWioIoT.tar
6.1.3.1.	All contents
6.1.4.	WioTruststore.jks
6.1.4.1.	Security provisions/files



7.	We have stripped out some of the contents of the java leaving you with a skeleton program. This is where we want you to complete some tasks to ensure there is communication between the devices and our IoT cloud service.



8.	If not downloading from Git. If you come across a versioning error in the pom file. Make sure you read “Maven client library Packaging” to fix the problem.

Have a look at WioConnectivityTest.java to familiarise yourself with how the code works.
Run the WioConnectivityTest.java file to make sure a luminance value and buzzer sound is recorded
8.1.	
8.1.1.	You need to get the current luminance value, test it and sound the buzzer if it's too low. See the WioConnectivityTest for examples of how to do this

8.2.	Replace the Buzzer with the LED Bar 

8.3.	WioLuminanceToLEDSkeleton.java
8.3.1.	Setup the WioStream, start it and use a Lambda to call the monitor.onWioEvent method when a "onWioEvent" is received. If you want call the logger to report the progress

8.3.2.	You need to get the current luminance value, and send it to the LED Bar. Remember to replace the buzzer on the Wio Node with the LED bar *AND* update the firmware! Note - the luminance value is a float, but the LED bad takes an int (0 - 1023) You may want to have a delay if the updates are to frequent.

7.4	WioOracleIoTIntegrationSkeleton.java 
8.3.3.	Register for the Led Bar command that calls the processLedBarCmd command. A lambda is easiest, but you could use an anonymous inner class if you liked. (WioLabConstants has a constant of the appropriate name to use.)


8.4.	Implement the methods needed for the following functions (The TODO’s)

9.	Device communicating with Oracle IoTCS

9.1.	Edit the run configurations for the java file you want to run with the IoT CS.
9.2.	Edit your host file and create an entry for the IOT service. i.e.
129.146.149.140 iotserver

9.3.	Put the WioTruststore.jks and Logging.properties in the folder you are running the ode from. We have chosen the root folder.

9.4.	If you see errors about the Derby database being started by a different instance you should delete the persistence store directory. 

Program Arguments: dev-Dublin-160.provision Dublin1 – Use your device number.

VM Arguments: -Djava.util.logging.config.file=Logging.properties -Djavax.net.ssl.trustStore=WioTruststore.jks -Djavax.net.ssl.trustStorePassword=secret
 
![](https://github.com/benscott1994/UKOUGIoT_JAVA/blob/master/xxx.png)

9.5.	Optionally : https://iotserver:10443/ui
Login: iot
Password welcome1

9.6.	Choose the Hamburger menu
9.7.	Click Devices
9.8.	Alerts and Messages
9.8.1.	Messages will appear as they come in.
If you want to see the device on the maps and to control your device ask Tim
9.9.	Watch as if by magic your IoT device appears in the cloud!


10.	Try other Sensors
10.1.	By now, you have completed all exercises for the workshop session. If you like, you can continue to try the Temperature & Humidity sensor and LED bar. Just follow with Exercise #2, replacing Light sensor with Temperature & Humidity sensor, replacing buzzer with LED bar.

Here are some examples of connecting various sensors to the Wio Board, for your reference:
Wio-node with light sensor and LED bar

![](https://github.com/benscott1994/UKOUGIoT_JAVA/blob/master/xxxxx.png)

Wio-node with temperature sensor and a buzzer

![](https://github.com/benscott1994/UKOUGIoT_JAVA/blob/master/xxxxxx.png)

11.	Go home and try more
11.1.	When you get home, the Wio Node device no longer has access to the WiFi network you used at IoT Workshop, so you need to follow this setup instruction - Getting Started, to set your home WiFi network SSID and password to Wio Node device, so it can connect to Internet.  Also you can use the Wio Global server, instead of the Customize server used in the IoT Workshop. You need sign up an account on the Global server, add your device to your account. Please just follow Getting Started guide, from step 1 to step 5. You can replace the Grove LED used in the guide, with LED bar we supplied.


