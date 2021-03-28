# Goal
The goal with this project was to be able to hear the sounds of a guitar and be able to tell if the guitar is playing a higher or lower note. If the guitar is playing on a lower note, the red LED should light up. If the guitar is playing on a note that's not low or high, it will have the green light, light up and if playing on a higher note, the white LED should light up. This would also appear on the serial monitor accordingly using the sound sensor.


# Process
To develop this I had to first make sure my breadboard was in check and that my Arduino was working properly. I then connected my board based upon the lecture given the previous week based upon the sound sensor.
### Board based upon lecture
![Class-Setup-with-Motor](https://github.com/zab3355/IGME-470/blob/main/project2/images/Screenshot_1.png)

Next I wanted to configure this to include LED's as well and have these working and programmed into their proper ports on the Arduino. I also was figuring out features or parts that I should add at this point. I decided to create an idea for an audio sensor, sensing how loud my music would get in the house. This is activated by the push of the push button! I decided to get to work on my circuit.

![Process_photo2_circuit](https://github.com/zab3355/IGME-470/blob/main/project2/images/Screenshot_2.png)

# Narrative, Issues, Discoveries & Results
I then decided to get the LED's to light up based off of noise. I was having trouble at first getting the mic to pick up to noise, which is shown by the red LED. The red LED means little noise, the white LED means your noise is at an ok level and the green LED means to turn it down.

![Working_LED-circuit](https://github.com/zab3355/IGME-470/blob/main/project2/images/Screenshot_3.png)

After this I was hard at work trying to get the sound sensor/mic to respond to sound upon a button press and to change the LED color dependent on how loud my music was getting.

# Result
### Fritzing
![Fritzing Diagram](https://github.com/zab3355/IGME-470/blob/main/project2/images/BreadBoardWiringProject2.jpg)

### Board


# Code


# Citations
* Arduino Sound Sensor Lecture
* Knock sensor tutorial
* Code from class
