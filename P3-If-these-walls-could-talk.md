# Goal
I originally had the idea to connect an Arduino to a Raspberry Pi. It deemed to be difficult due to not having the parts to properly connect the Arduino and Raspberry Pi over Wifi, after looking through various tutorials. I decided instead to have both of these devices interact in some capacity using Serial. The original idea of this would be to have a Raspberry Pi be able to view and modify what an Arduino can do and vice versa, but only got so far with it.

# Process
I first had to wipe the dust off of my old Raspberry Pi 3 and get LED's to light up. This was done using a simple blink program using Python 2 and GPIO (Raspberry Pi equivalent of digital). 
![LED Light up Raspberry Pi](https://github.com/zab3355/IGME-470/blob/main/project3/images/raspberrypiled.jpg)

After this I added a button to my Raspberry Pi for when the button is pressed, the LED's light up. This was supposed to be sent to serial whenever the button was pressed and the Arduino could receive it. This is how an LED behaves when the button is pressed.



After this I setup my Arduino onto the Raspberry Pi. I had to make sure blink would work on my Arduino which took quite a bit of work due to the old Linux version on my Raspberry Pi. The SAMD Board Manager plugin wouldn't work for my version of Linux, so t
his was a necessary step. I also had to install Adafruit SAMD board plugins to get this working properly due to running this on the Arduino editor.
![Raspberry Pi Updating](https://github.com/zab3355/IGME-470/blob/main/project3/images/raspberrypiupdate.jpg)

I worked to update this as well as test a simple serial script for this and tested a temperature sensor from my Raspberry Pi in order to see if this connection was working.

After this I decided to just try to connect serial connections between the two devices. Each device is able to read whatever is within the serial port. I tested this with wireless connections as well since both serial connections are connected. 

I decided to go with two temperature sensors and added an LED connection to this to test if it's actually working. I also used a touch sensor instead of a button for my Arduino LED's.



# Result


# Fritzing
### Arduino
![Arduino-Frtizing](https://github.com/zab3355/IGME-470/blob/main/project3/images/arduinoFrtizing.jpg)
### Raspberry Pi
![Raspberry-Pi-Fritzing](https://github.com/zab3355/IGME-470/blob/main/project3/images/raspberrypiFritzing.jpg)

# Citations
* https://thepihut.com/blogs/raspberry-pi-tutorials/27968772-turning-on-an-led-with-your-raspberry-pis-gpio-pins
* https://www.makeuseof.com/beginners-guide-to-raspberry-pi-breadboarding-with-simon/
* https://www.raspberrypi.org/documentation/raspbian/updating.md
* https://www.raspberrypi.org/forums/viewtopic.php?t=111882 (For sending data over serial)
* Arduino Wifi Client tutorial written by Carlos Castellanos
* https://www.raspberrypi.org/forums/viewtopic.php?t=276474 (Used for Raspberry Pi Wifi connection)

# Code
### Arduino


### Raspberry Pi 



