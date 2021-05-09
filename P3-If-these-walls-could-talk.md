# Goal
I originally had the idea to connect an Arduino to a Raspberry Pi. It deemed to be difficult due to not having the parts to properly connect the Arduino and Raspberry Pi over Wifi, after looking through various tutorials. I decided instead to have both of these devices interact in some capacity. 

# Process
I first had to wipe the dust off of my old Raspberry Pi 3 and get LED's to light up. This was done using a simple blink program using Python 2 and GPIO (Raspberry Pi equivalent of digital). 


After this I added a button to my Raspberry Pi for when the button is pressed, the LED's light up. This was supposed to be sent to serial whenever the button was pressed and the Arduino could possibly receive it ideally.


After this I setup my Arduino onto the Raspberry Pi.

# Code
### Arduino

### Raspberry Pi 


# References
* https://thepihut.com/blogs/raspberry-pi-tutorials/27968772-turning-on-an-led-with-your-raspberry-pis-gpio-pins
* https://www.makeuseof.com/beginners-guide-to-raspberry-pi-breadboarding-with-simon/
