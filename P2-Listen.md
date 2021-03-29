# Goal
I originally had the idea of possibly using my guitar to read specific frequencies and show the colors of LED's to show the different frequencies, but due to time and trouble with my sound sensor I scaled down my idea to be a noise detector.

The goal with this project was to be able to hear the sounds of a how loud my music gets. If my music is playing super loud, it will have the green light, light up and if playing on a mid noise level, the white LED should light up and a red LED if there's little noise. This would also appear on the serial monitor accordingly using the sound sensor.


# Process
To develop this I had to first make sure my breadboard was in check and that my Arduino was working properly. I then connected my board based upon the lecture given the previous week based upon the sound sensor.
### Board based upon lecture
![Class-Setup-with-Motor](https://github.com/zab3355/IGME-470/blob/main/project2/images/Screenshot_1.png)

Next I wanted to configure this to include LED's as well and have these working and programmed into their proper ports on the Arduino. I also was figuring out features or parts that I should add at this point. I decided to create an idea for an audio sensor, sensing how loud my music would get in the house. This is activated by the push of the push button! I decided to get to work on my circuit.

![Process_photo2_circuit](https://github.com/zab3355/IGME-470/blob/main/project2/images/Screenshot_2.png)

# Narrative, Issues, Discoveries & Results
I then decided to get the LED's to light up based off of noise. I was having trouble at first getting the mic to pick up to noise, which is shown by the red LED. The red LED means little noise, the white LED means your noise is at an ok level and the green LED means to turn it down.

![Working_LED-circuit](https://github.com/zab3355/IGME-470/blob/main/project2/images/Screenshot_3.png)

After this I was hard at work trying to get the sound sensor/mic to respond to sound upon a button press and to change the LED color dependent on how loud my music was getting. This was and still is a bit of a buggy process as the mic had a bit of delay with getting the sound sensor reading back, so I added delays to the LED's. I'm still working on fixing this up as it's a bit buggy and sometimes doesn't work properly. I also might have had a malfunction with my USB Port but also looking into this.

# Result
### Loud Noise behavior
_Lights very dim I might have to change the LED_
![green-noise](https://github.com/zab3355/IGME-470/blob/main/project2/images/greennoise.png)

### Medium Noise behavior
![Medium-Noise](https://github.com/zab3355/IGME-470/blob/main/project2/images/whitenoise.png)

### Little Noise behavior
![Little-noise](https://github.com/zab3355/IGME-470/blob/main/project2/images/rednoise.png)

### Fritzing
![Fritzing diagram](https://github.com/zab3355/IGME-470/blob/main/project2/images/BreadBoardWiring2Project.png)


# Citations
* Arduino Sound Sensor Lecture
* Knock sensor tutorial
* Code from class

# Code
```/* LED connected to digital pins */
const int ledPinRed = 3;     
const int ledPinWhite = 4; 
const int ledPinGreen = 5; 

/* Analog Pins */
const int buttonPin = 16;    
const int mic = A3; 

//from knock sensor tutorial
unsigned long lastSensorRead = 0;  // the last time the sensor was read

// variables will change:
int buttonState = 0;         // variable for reading the pushbutton status
int sensorReading = 0;      // variable to store the value read from the sensor pin

int sensorReadOver = 0;      

void setup() {
  //LED Setup
  pinMode(ledPinRed, OUTPUT);
  pinMode(ledPinGreen, OUTPUT);
  pinMode(ledPinWhite, OUTPUT);

  pinMode(buttonPin, INPUT);
  
  // use the serial port
  Serial.begin(9600);      
}

void loop() {
     //read analog and digital sensors
    sensorReading = analogRead(mic);
    buttonState = digitalRead(buttonPin);
    sensorReadOver = analogRead(sensorReading);

    // read the mic 
    Serial.print("Mic Level "); 
    Serial.println(analogRead(sensorReading));

    if (buttonState == HIGH) {
        //check for noise
        if (sensorReadOver > 20 && sensorReadOver < 400) {
          delay(10);
          Serial.print("Red Low Noise"); 
          Serial.println(analogRead(sensorReadOver));    
          // turn LED on:
          digitalWrite(ledPinRed, HIGH);
          digitalWrite(ledPinGreen, LOW);          
          digitalWrite(ledPinWhite, LOW);  
        }
        //check for louder noise
        else if (sensorReadOver > 430 && sensorReadOver < 500) {
          delay(10);
          Serial.print("White some Noise");  
          Serial.println(analogRead(sensorReadOver));    
          // turn LED on:
          digitalWrite(ledPinWhite, LOW);  
          digitalWrite(ledPinGreen, HIGH);          
          digitalWrite(ledPinRed, LOW);  
        }
         //check for super loud noise
         else if (sensorReadOver > 500) {
          // delay(10);      
          Serial.print("Green Loud!");  
          Serial.println(analogRead(sensorReadOver)); 
          // turn LED on:
          digitalWrite(ledPinGreen, HIGH);
          digitalWrite(ledPinWhite, LOW);          
          digitalWrite(ledPinRed, LOW);  
         }
    }
    else {
      // turn LED off:
      digitalWrite(ledPinRed, LOW);
      digitalWrite(ledPinGreen, LOW);          
      digitalWrite(ledPinWhite, LOW);    
     }
}
