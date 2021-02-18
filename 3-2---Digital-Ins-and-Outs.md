# About
I wanted to create a circuit that had a Digital LED, as well as 2 regular LEDS that would light up dependent on which switch is pressed. These LED's would blink for 1000ms in a loop until the switch is turned off. 

### Note
I have yet to test if this works as I'm in the process of getting another Arduino.

# First LED
Here's an example of a circuit that should have an LED light up when the switch activates:

![Arduino-First-LED](https://github.com/zab3355/IGME-470/blob/main/screenshots/inClassCircuit.jpg)

# Digital Ins and Outs Circuit
Here's my circuit for Digital In's and Out's:
![Arduino-LED-Circuit](https://github.com/zab3355/IGME-470/blob/main/screenshots/assignment1.png)

# Code
## Sources 
* [http://www.arduino.cc/en/Tutorial/Button](http://www.arduino.cc/en/Tutorial/Button)`
* [https://www.circuitbasics.com/arduino-basics-controlling-led/](https://www.circuitbasics.com/arduino-basics-controlling-led/)

```// constants won't change. They're used here to set pin numbers: 
const int buttonPin = 1;     // the number of the pushbutton pin
const int buttonPin2 = 2;     // the number of the pushbutton pin
const int ledPin =  5;      // the number of the LED pin
const int ledPin2 =  8;      // the number of the LED pin

// variables will change:
int buttonState = 0;         // variable for reading the pushbutton status`
int buttonState2 = 0;

void setup() {
  // initialize the LED pin as an output:
  pinMode(ledPin, OUTPUT);
  pinMode(ledPin2, OUTPUT);
  pinMode(ledPin3, OUTPUT);
  // initialize the pushbutton pin as an input:
  pinMode(buttonPin, INPUT);
  pinMode(buttonPin2, INPUT);
}

void loop() {
  // read the state of the pushbutton value:
  buttonState = digitalRead(buttonPin);
  buttonState2 = digitalRead(buttonPin2);

  // check if the pushbutton is pressed. If it is, the buttonState is HIGH:
  if (buttonState == HIGH) {
    // turn LED on:
    digitalWrite(ledPin, HIGH);
    delay(1000); 
    digitalWrite(ledPin2, HIGH);
    delay(1000); 
  } else {
    // turn LED off:
    digitalWrite(ledPin, LOW);
    delay(1000); 
    digitalWrite(ledPin2, LOW);
    delay(1000); 
  }
}