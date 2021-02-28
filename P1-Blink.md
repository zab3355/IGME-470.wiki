
# Project 1 - Blink

## Goal
The goal of this project was to create a simplified version of two truths and a lie. A user would tell someone a statement and the user would have to press the proper button that will light up an LED. If the yellow button is pressed, the green and blue LED will light up, if the touch sensor is pressed, the red and white LED will light up. If neither is being pressed, the LED's should all turn off.

## Process 
To develop this I had to start from square one. I first received my new Arduino and had to get an LED to light up. This turned out to work after the first few attempts of setting up the wiring and running the default Button script which can be found [here.](https://www.programmingelectronics.com/tutorial-17-using-a-button-old-version/) 

### LED lighting up!
![LED Lights Up](https://github.com/zab3355/IGME-470/blob/main/project1/LEDLightup.png)

Next I needed to make sure both buttons would light up dependent on which was pressed. This was and still is a bit finicky due to the wiring, but I was able to get both of these to light up.

### LED's lighting up based upon Button Press 
![Both LED's light up](https://github.com/zab3355/IGME-470/blob/main/project1/LED2.png)
_blue/white LED is lit on the left just is hard to see._

I then started to debug using the DFRobot Digital White LED to see if my sensors were working. This is where a lot of problems came into play as I was trying to configure everything correctly to respond to their proper buttons. The goal still is to get this working properly as right now the behavior of the LED's will not change if another button is pressed and I'm continuing to make developments through this issue. I'm attempting to use Serial printing to debug this.

## Narrative, Discoveries & Results
I was playing around with analog reading and writing versus digital reading and writing in this project as well and this was interesting. I was considering adding values to my LED's to fade dependent on how hard the touch sensor was pressed. I decided to go against this as this would not be beneficial for this project necessarily. For future projects I will use analog reading/writing to play around with this as I was able to get my Red LED to respond to this.

For the future I will definitely work on the organization of the parts on my breadboard, as it became difficult to wire my buttons via the analog ports and I used my long blue wires in order to reach ports of the Arduino. 

### Project Design
![LED behavior if button pressed on truth.](https://github.com/zab3355/IGME-470/blob/main/project1/TruthLED.png)
_Green on truth and left white LED lights up, Serial prints output_

![LED behavior if Lie is selected.](https://github.com/zab3355/IGME-470/blob/main/project1/FalseLED.png)
_Red on Lie selection and right white LED lights up, Serial prints output_

### Fritzing
![Fritzing diagram](https://github.com/zab3355/IGME-470/blob/main/project1/FritizingScreenshot.png)

## Code
## Citations
* Arduino - Button Pin Tutorial
* [https://www.programmingelectronics.com/tutorial-17-using-a-button-old-version/](https://www.programmingelectronics.com/tutorial-17-using-a-button-old-version/)

```// constants won't change. They're used here to set pin numbers:
const int ledPinWhiteLeft =  2;  
const int ledPinGreen = 3; 
const int ledPinWhiteRight = 4;
const int ledPinRed = 5;

const int ButtonPinYellow = 6;
const int ButtonPinTouch = 7;

// variables will change:
int buttonStateYellow = 0;
int buttonStateTouch = 0; 

void setup() {
  // initialize the LED pin as an output:
  pinMode(ledPinWhiteLeft, OUTPUT);
  pinMode(ledPinGreen, OUTPUT);
  pinMode(ledPinWhiteRight, OUTPUT);
  pinMode(ledPinRed, OUTPUT);

  pinMode(ButtonPinYellow, INPUT);
  pinMode(ButtonPinTouch, INPUT);

  Serial.begin(9600);
}

void loop() {
  // read the state of the pushbutton value:
  buttonStateYellow = digitalRead(ButtonPinYellow);
  buttonStateTouch = digitalRead(ButtonPinTouch);
  // check if the pushbutton is pressed. If it is, the buttonState is HIGH:

  if (buttonStateYellow == HIGH) {
    // turn LED on:
    digitalWrite(ledPinWhiteLeft, HIGH);
    digitalWrite(ledPinGreen, HIGH);

    digitalWrite(ledPinWhiteRight, LOW);
    digitalWrite(ledPinRed, LOW);

    Serial.println(buttonStateYellow);
    buttonStateYellow = 0;
    
  } 
  else if (buttonStateTouch == HIGH){
    digitalWrite(ledPinWhiteRight, HIGH);
    digitalWrite(ledPinRed, HIGH);

    digitalWrite(ledPinWhiteLeft, LOW);
    digitalWrite(ledPinGreen, LOW);

    Serial.println(buttonStateTouch);
    buttonStateTouch = 0;
        
  } else {
    // turn LEDs off:
    digitalWrite(ledPinWhiteRight, LOW);
    digitalWrite(ledPinRed, LOW);
    digitalWrite(ledPinWhiteLeft, LOW);
    digitalWrite(ledPinGreen, LOW);
    delay(1000);
    buttonStateYellow = 1;
    buttonStateTouch = 1;
  }
}