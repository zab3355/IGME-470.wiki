# Goal
I originally had the idea to connect an Arduino to a Raspberry Pi. It deemed to be difficult due to not having the parts to properly connect the Arduino and Raspberry Pi over Wifi. I decided to make a dual weather machine with lights indicating originally the temperature dependent on what the Arduino serial said. I was not able to have the Raspberry Pi read the Arduino's serial monitor due to issues with my Linux OS on the Raspberry Pi 3 I own. I was able to tell if the Raspberry Pi existed on my network through adding the connection to my existing IP and port. 

# Process
I first had to wipe the dust off of my old Raspberry Pi 3. I followed various tutorials and looked over various ways to possibly do this. To start I had to get LED's to light up. This was done using a simple blink program using Python 2 and GPIO (Raspberry Pi equivalent of digital). 
![LED Light up Raspberry Pi](https://github.com/zab3355/IGME-470/blob/main/project3/images/raspberrypiled.jpg)

After this I added a button to my Raspberry Pi for when the button is pressed, the LED's light up. This was supposed to be sent to serial whenever the button was pressed and the Arduino could receive it. This is how an LED behaves when the button is pressed.

![button pressed](https://github.com/zab3355/IGME-470/blob/main/project3/images/raspberryPibuttonpress.jpg)

After this I setup my Arduino onto the Raspberry Pi. I had to make sure blink would work on my Arduino which took quite a bit of work due to the old Linux version on my Raspberry Pi. The SAMD Board Manager plugin wouldn't work for my version of Linux, so this was a necessary step. I also had to install Adafruit SAMD board plugins to get this working properly due to running this on the Arduino editor.
![Raspberry Pi Updating](https://github.com/zab3355/IGME-470/blob/main/project3/images/raspberrypiupdate.jpg)

I worked to update this as well as test a simple serial script for this and tested a temperature sensor from my Raspberry Pi in order to see if this connection was working.

After this I decided to just try to connect serial connections between the two devices. Each device is able to read whatever is within the serial port. I tested this with wireless connections as well since both serial connections are connected. 

I decided to go with two temperature sensors and added an LED connection to this to test if it's actually working. I also used a touch sensor instead of a button for my Arduino LED's and to activate the temperature sensor. 

I was able to get temperature readings from the Arduino but not the Raspberry Pi as I ran into problem with reading the serial port of the Arduino on the Raspberry Pi. In order to do this the Arduino must share a port with the Raspberry Pi, and I couldn't accomplish this due to my issues with my Raspberry Pi's Linux version. I was only able to update to 2.19 and not 2.28. I will keep investigating what else I could do to resolve this.


# Result
[Click here for a video!](https://github.com/zab3355/IGME-470/blob/main/project3/images/demo.mov)
![Raspberry Pi and Arduino picture](https://github.com/zab3355/IGME-470/blob/main/project3/images/raspberryandarduinofinal.jpg)
The result is able to have a serial connection showing the temperature, LEDS lit up and recognize the server connection of a raspberry pi over my Wifi.

# Fritzing
### Arduino
![Arduino-Frtizing](https://github.com/zab3355/IGME-470/blob/main/project3/images/arduinoFrtizing.jpg)
### Raspberry Pi
![Raspberry-Pi-Fritzing](https://github.com/zab3355/IGME-470/blob/main/project3/images/raspberrypiFritzing.jpg)

# Citations
* https://thepihut.com/blogs/raspberry-pi-tutorials/27968772-turning-on-an-led-with-your-raspberry-pis-gpio-pins
* https://www.makeuseof.com/beginners-guide-to-raspberry-pi-breadboarding-with-simon/
* https://www.raspberrypi.org/documentation/raspbian/updating.md
* https://docs.python.org/2.7/library/socket.html
* https://www.raspberrypi.org/forums/viewtopic.php?t=111882 (For sending data over serial, used in Raspberry Pi code)
* Arduino Wifi Client tutorial written by Carlos Castellanos and W Michelle Harris
* https://www.raspberrypi.org/forums/viewtopic.php?t=276474 (Used for Raspberry Pi Wifi connection)
* https://www.arduino.cc/en/Tutorial/LibraryExamples/WiFiNINAWiFiWebClient
* https://www.youtube.com/watch?v=3QSsnnbJYFc (One tutorial I followed on Serial connection)
* https://roboticsbackend.com/raspberry-pi-arduino-serial-communication/

# Code

### Raspberry Pi 

````
import RPi.GPIO as GPIO

import Adafruit_GPIO.SPI as SPI

import time
import socket
import re
import serial 

GPIO.setmode(GPIO.BOARD)
GPIO.setwarnings(False)

port = 61650
address = '127.0.0.1'
connections = []

blue = 26
yellow = 19
green = 13

sock = socket.socket(socket.AF_INET, socket.SOCK_STREAM)

GPIO.setup(blue, GPIO.OUT)
GPIO.setup(yellow, GPIO.OUT)
GPIO.setup(green, GPIO.OUT)
GPIO.setup(31, GPIO.IN, pull_up_down=GPIO.PUD_UP)

buttonPressed = True

try:
    serverAddress = (address, port)
    sock.bind(serverAddress)
    sock.listen(5)

    while True:
        print('Waiting for connection')
        connection, client = sock.accept()
        print deviceConnection(connection, client)
        GPIO.output(blue, GPIO.HIGH)
        GPIO.output(yellow, GPIO.HIGH)
        GPIO.output(green, GPIO.HIGH)
        time.sleep(3)
        ser = serial.Serial(port, 9600)
        while True:
            read_serial = ser.readLine()
            print read_serial
            
        connection.sendall('Raspbery Pi LEDs!'.encode())

finally:
    for index in connections:
        index.connection.close()
while buttonPressed:
    ledButtonState = GPIO.input(31)
    if ledButtonState == 0:


        GPIO.output(blue, GPIO.HIGH)
        GPIO.output(yellow, GPIO.HIGH)
        GPIO.output(green, GPIO.HIGH)
        time.sleep(3)
        print "LEDs on"
        print "LEDs off"
        GPIO.output(blue,GPIO.LOW)
        GPIO.output(yellow,GPIO.LOW)
        GPIO.output(green,GPIO.LOW)

````
### Arduino
````
#include <SPI.h>
#include <WiFiNINA.h>

#include "arduino_secrets.h" 

/*
   please enter your sensitive data in the arduino_secrets.h file
*/
//char ssid[] = "RIT-Legacy";       // Name of WPA2 enterprise network (unused for WPA)
const char ssid[] = SECRET_SSID;        // WPA2 enterprise username or WPA network name
const char pass[] = SECRET_PASS;  // WPA2 enterprise user password or WPA network password
const unsigned int keyIndex = 0;  // your network key Index number (needed only for WEP)

int status = WL_IDLE_STATUS;

/* LED connected to digital pins */
const int ledPinWhite = 5;     
const int ledPinBlue = 6; 
const int ledPinRed = 2; 

int ButtonPinTouch = 15;
int tempSensor = A2;

int tempValue;
int tempData;

int buttonStateTouch= 0;
int wifiPort = 61650;
WiFiServer server(wifiPort);         // create a server on port wifiPort

WiFiClient clientSelf;               // will be a web client
IPAddress thatIP(127, 0, 0, 1);    //ip address of other Nano to connect to (same port)

boolean alreadyConnected = false;    // whether or not the client was connected previously

const unsigned int ledPin = 9;       // the PWM pin the LED is attached to
const unsigned int sensorPin = 0;    // analog pin 0

void setup() {
  //LED Setup
  pinMode(ledPinRed, OUTPUT);
  pinMode(ledPinBlue, OUTPUT);
  pinMode(ledPinWhite, OUTPUT);
  pinMode(ButtonPinTouch, INPUT);
  
  Serial.begin(9600);

  // check the status of the wifi module
  if (WiFi.status() == WL_NO_MODULE) {
    Serial.println(F("Communication with WiFi module failed!"));
    // don't continue
    while (true);
  }

  String fv = WiFi.firmwareVersion();
  if (fv < WIFI_FIRMWARE_LATEST_VERSION) {
    Serial.println(F("Please upgrade the firmware"));
  }

  // attempt to connect to the wifi network
  while (status != WL_CONNECTED) {
    Serial.print(F("Attempting to connect to Network named: "));
    // Connect to WPA/WPA2 network.
    // If using a WEP network use WiFi.begin(ssid, keyIndex, key);
    // If using an open network use WiFi.begin(ssid);
    status = WiFi.begin(ssid, pass);
    //status = WiFi.beginEnterprise(ssid, user, pass);

    // wait 10 seconds for connection
    delay(10000);
  }

  Serial.println("Connected to wifi");
       digitalWrite(ledPinBlue, HIGH);
      digitalWrite(ledPinRed, HIGH);
      digitalWrite(ledPinWhite, HIGH);
  Serial.print("SSID: ");
  Serial.println(WiFi.SSID()); // the SSID of the network you're connected to
  IPAddress ip = WiFi.localIP(); // this board's IP address
  Serial.print("My IP Address: ");  // Share this with your networking partner!
  Serial.println(ip);               //double check in browser as http://ip

  // start the server
  Serial.println(F("\nStarting server..."));
  server.begin();

  // start the client
  httpRequest();
}

void loop() {
   buttonStateTouch = digitalRead(ButtonPinTouch);
    
  /** Server code **/
  // wait for a new client
  WiFiClient clientOutside = server.available();

  // when the client sends data, reply with data from the server
  if (clientOutside) {
    if (!alreadyConnected) {
      // clean out the input buffer
      clientOutside.flush();
      Serial.println(F("We have a new client"));
      alreadyConnected = true;
    }

    // read the analog sensor value and send to client
    int outVal = analogRead(sensorPin);
    server.println(outVal);
    Serial.print("To client: ");
    Serial.println(outVal);
    delay(5); // slight delay to keep things stable
  }

  /*** Client code **/
  // if there are incoming bytes available
  // from the outside server, read them and print them:
  String inString = "";
  while (clientSelf.available() > 0) {
    char c = clientSelf.read();
    if (c != 10) { // look for a new line ('\n' or ASCII 10)
      inString += c;
    } else {
      break; //end of line, so break out of while
    }
  }
  //If received useful value, use it to set LED value
  if (inString.length() > 0) {
    Serial.print("Received as client: ");
    if (buttonStateTouch == HIGH){
      digitalWrite(ledPinBlue, HIGH);
      digitalWrite(ledPinRed, HIGH);
      digitalWrite(ledPinWhite, HIGH);
      tempValue=analogRead(2);//Connect LM35 on Analog 2
      tempData=(500 * tempValue) /1024;;
      Serial.print("Temp:"); //Display the temperature on Serial monitor
      Serial.print(tempData);
      Serial.println("C");
      Serial.print(ledPinBlue + ledPinRed + ledPinWhite);
      delay(500);

      Serial.println(buttonStateTouch);
      buttonStateTouch = 0;
        
    } else {
      // turn LEDs off:
      digitalWrite(ledPinRed, LOW);
      digitalWrite(ledPinWhite, LOW);
      digitalWrite(ledPinBlue, LOW);
      delay(1000);
      buttonStateTouch = 1;
  }
  
    Serial.println(inString);
    int pwmVal = inString.toInt() / 4; //scale down
    analogWrite(ledPin, pwmVal);
  }

  if (!clientSelf.connected()) { //try to connect again
    delay(1000);
    httpRequest();
  }
}

// this method makes a HTTP client connection to the other server:
//via https://www.arduino.cc/en/Tutorial/LibraryExamples/WebClientRepeating
void httpRequest() {
  // close any connection before send a new request.
  clientSelf.stop();

  Serial.println("\nStarting connection to outside server...");
  // if you get a connection, report back via serial:
  if (clientSelf.connect(thatIP, wifiPort)) {
    Serial.println("connected to server");
    tempValue=analogRead(tempSensor);
    tempData=(500 * tempValue) /1024;;
    Serial.print("Temp:"); //Display the temperature on Serial monitor
    Serial.print(tempData);
    Serial.println("C");
    delay(500);

    // Make a HTTP request:
    clientSelf.println("GET / HTTP/1.1");
    clientSelf.print("Host: ");
    clientSelf.println(thatIP);

  } else {
    Serial.println("Connection to outside server failed");
  }
}