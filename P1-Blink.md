
# Project 1 - Blink

## Goal
The goal of this project was to create a simplified version of two truths and a lie. A user would tell someone a statement and the user would have to press the proper button that will light up an LED. If the yellow button is pressed, the green and blue LED will light up, if the red button is pressed, the red and white LED will light up. If neither is being pressed, the LED's should all turn off.

## Process 
To develop this I had to start from square one. I first received my new Arduino and had to get an LED to light up. This turned out to work after the first few attempts of setting up the wiring and running the default Button script which can be found [here.](https://www.programmingelectronics.com/tutorial-17-using-a-button-old-version/) 

### LED lighting up!
![LED Lights Up](https://github.com/zab3355/IGME-470/blob/main/project1/LEDLightup.png)

Next I needed to make sure both buttons would light up dependent on which was pressed. This was and still is a bit finicky due to the wiring, but I was able to get both of these to light up

### LED's lighting up based upon Button Press 
![Both LED's light up](https://github.com/zab3355/IGME-470/blob/main/project1/LED2.png)
_blue/white LED is lit on the left just is hard to see._

## Narrative, Discoveries & Results
For the future I will definitely work on the organization of the parts on my breadboard, as it became difficult to wire my buttons via the analog ports and I used my long blue wires in order to reach the analog ports of the Arduino. 

### Project Design

### Fritzing


## Code
```// constants won't change. They're used here to set pin numbers:
const int ledPinWhiteLeft =  2;  
const int ledPinGreen = 3; 
const int ledPinWhiteRight = 4;
const int ledPinRed = 4;

const int ButtonPinYellow = 15;
const int ButtonPinRed = 16;

// variables will change:
int buttonStateYellow = 0;         // variable for reading the pushbutton status
int buttonStateRed = 0; 

void setup() {
  // initialize the LED pin as an output:
  pinMode(ledPinWhiteLeft, OUTPUT);
  pinMode(ledPinGreen, OUTPUT);
  pinMode(ledPinWhiteRight, OUTPUT);
  pinMode(ledPinRed, OUTPUT);

  
  pinMode(ButtonPinYellow, INPUT);
  pinMode(ButtonPinRed, INPUT);
}

void loop() {
  // read the state of the pushbutton value:
  buttonStateYellow = digitalRead(ButtonPinYellow);
  buttonStateRed = digitalRead(ButtonPinRed);
  
  // check if the pushbutton is pressed. If it is, the buttonState is HIGH:
  if (buttonStateYellow == HIGH) {
    // turn LED on:
    digitalWrite(ledPinWhiteLeft, HIGH);
    digitalWrite(ledPinGreen, HIGH);
    delay(1000);
    digitalWrite(ledPinWhiteRight, LOW);
    digitalWrite(ledPinRed, LOW);
    
  } else if (buttonStateRed == HIGH) {
    digitalWrite(ledPinWhiteRight, HIGH);
    digitalWrite(ledPinRed, HIGH);
    delay(1000);
    digitalWrite(ledPinWhiteLeft, LOW);
    digitalWrite(ledPinGreen, LOW);
  } else {
    // turn LEDs off:
    digitalWrite(ledPinWhiteRight, LOW);
    digitalWrite(ledPinRed, LOW);
    digitalWrite(ledPinWhiteLeft, LOW);
    digitalWrite(ledPinGreen, LOW);
  }
}```

## Citations
* Arduino - Button Pin Tutorial
* Arduino - 
* [https://www.programmingelectronics.com/tutorial-17-using-a-button-old-version/](https://www.programmingelectronics.com/tutorial-17-using-a-button-old-version/)



