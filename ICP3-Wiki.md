## **Github:**

•	Github.com/AnthonyYos/IoT
•	github.com/aaackc
•	github.com/s0720bae
•	github.com/Alshaikh1abbas

## **Video:**

Light sensor
https://m.youtube.com/watch?v=VFet4nF8yuY

UV sensor
https://m.youtube.com/watch?v=m1BjQCFqr3I

Dust sensor 
https://m.youtube.com/watch?v=U5Cwpnk1ybw

Barometer sensor 
https://m.youtube.com/watch?v=_xlOQh04ntg

Temperature and Humidity sensor 
https://m.youtube.com/watch?v=hvivq4QZbSg

ICP3 video
https://www.youtube.com/watch?v=igG3YA4GpmM&feature=youtu.be

## **Introduction:**

The goal of ICP3 was to read weather humidity sensor, barometer sensor, UV sensor, dust sensor, and light sensor and transmit all readings to LCD and then through Wi-fi to thingspeak using the API writing key, to analyze given data into graphical information.

## **Approaches/ Methods:**

•	First we needed to correctly wire the LCD to the Arduino and display a message to confirm the connections were correct. 
•	Second we had all sensors connected to the circuit and then we tested them to make sure that they come with good reading on LCD.
•	we had to create a connection via Wi-Fi between the Arduino and Thingspeak using an API key to get all sensors data graphically.
•	We changed codes on Arduino for the sensors and to integrate all of the modules together to transmit the data in different diagrams on Thingspeak.

## **Workflow:**

First we connected both the LCD monitor and Wi-Fi to the circuit. Also, started to connect all sensors in order. After getting the correct connections, Wi-Fi was connected in wrong input. We had some difficulty integrating all modules to work in one code in order to display it on thingspeak .

## **Circuit Diagram:**

![](https://github.com/aaackc/IOT/blob/master/ICP3/Documentation/20190906_111512.jpg)
![](https://github.com/aaackc/IOT/blob/master/ICP3/Documentation/20190906_111520.jpg)

## **Parameters:**

•	LCD prints sensor results 
•	Wi-fi was changed to connect to a specific hotspot, and use a thingspeak write API key
•	We adjusted the code to transmit results on thingspeak.
•	Also adjusted the code to show same results on LCD monitor. 
•	Added library code to enable barometer, and temperature sensors.

## **Evaluation & Discussion:**

There were some confusions on how display results on both LCD and Thingspeak, after many tries, we were able to make it happen. Integrated all codes of the sensors to work as one single code. Wi-Fi was connected wrong so spent a lot of time thinking that was because of the code but it wasn’t. We were able to show some results on Thingspeak and there is a screenshot for that in documentation folder. 

## **Conclusion:**

We finally were able to do all 3 assignments’ parts as defining sensors and display them on LCD screen and Thingspeak web page with phone app too. The hardest part was integrating all sensors in one code to work side by side in one code. The most important thing in this lecture that we learned how does each sensor work and how Arduino makes it easier with some code adjusting.
