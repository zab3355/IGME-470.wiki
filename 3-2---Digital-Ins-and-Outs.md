# About
I wanted to create a circuit that had a Digital LED, as well as 2 regular LEDS that would light up dependent on which switch is pressed. These LED's would blink for 1000ms in a loop until the switch is turned off. 

###Note
I have yet to test if this works as I'm in the process of getting another Arduino.

# First LED
Here's an example of a circuit that is able to have an LED light up. When the switch is activated, the LED will light up.

![Arduino-First-LED](https://lh3.googleusercontent.com/YHR9W6wU7w-lSgKYleSVAZzsysoGBHcBpASNDKRfhOZTkvkLDWDD9oigs8s0us94f0035OTTGOz4z149B8AXDPEE4ub3_wAsKR7JVbmQ4mdKQuMzMfz4bOoaTjsk71TVFCmejwO9AWdpi1ND6qWc_MXj6VJukF73Qu_X5XoV6rwt8VaOqCvJm5IhC_LkjX8SdbUdT8bk4CHi6E3fKZ3lWlH0ACNorcHKCh3boO536qDubq32hxPJCCZ9_oRfhT6cIOP1eRlfUGZQA3vc1Kp5A14nLPLEokEY4V-4TU2H6bGEW6GQPp-rC3IyKxW9ARXM7XA6SV4QdEzTehReyzoeYs9Pnu0e30_Awwyys3WW3uUTFNBV_cyA5puqy48COhaidTW_u2rxJVo1MHr3ha-wXSvzVfCs7IfLbu9mD5e7UeDJBa8GOYliavQHDFWeu3oRJh9Ow4BaL8VS9R9-o9EY6n5cQTfK79oO6wHWuCG6zW9BXW_KLsM-CI1E1tkioT0eQN9qBbdikpVPy8IIv7FjpdCmy-qtzpJBcYg32CJM-KXIVhGEMdypVFROFsanNag_Pj0ex7nwETy0P3GYH3__X-PnTDKhodp6opzvCR9JGGU6mJLrCGICKgGUmflSvMVSH_4MDDSz5QC6vj7tzYaY2XL3T99sqjJbk11MxEV2ZQOCWHYOS55R_Yu_tYE=w1174-h880-no?authuser=5)

# Digital Ins and Outs Circuit
<img src="https://imgur.com/qWmfHA9" width="800" />
![Arduino-LED-Circuit](/screenshots/assignment1.png)

# Code
## Sources 
[http://www.arduino.cc/en/Tutorial/Button](http://www.arduino.cc/en/Tutorial/Button)
[https://www.circuitbasics.com/arduino-basics-controlling-led/](https://www.circuitbasics.com/arduino-basics-controlling-led/)

`// constants won't change. They're used here to set pin numbers: 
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
}`