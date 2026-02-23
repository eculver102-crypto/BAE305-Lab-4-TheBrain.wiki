# Lab 4. The Brain: Microcontrollers
* By: Emily Culver and Gretchen Wahoff
* Date: February 21, 2026

# Introduction
The purpose of this lab was to learn the basics of microcontrollers. Microcontrollers are the "brain" of lots of electronic devices. Using our computers, the simple circuits we built, and the Arduino IDE software, we programmed, compiled, and uploaded code to our controller.  Through this process, we refreshed our coding background, became more familiar with the Arduino IDE software, and increased our understanding of circuits and circuit components. We also explored the concepts, including the difference between analog and digital signals and Pulse Width Modulation (PWM).

# Methods

## Equipment Used

* RedBoard 
* Oscilloscope
* Breadboard and base plate
* 330 Ω resistor
* 1KΩ potentiometer
* Blue LED
* Photoresistor
* A computer running Arduino IDE

## Test Procedures

**Objective: Familiarize yourself with the Arduino IDE and RedBoard** 
At the start of this lab, both lab partners needed a refresher on coding language. We learned that code in Arduino has three sections: Initialization, where variables are created and settings are initialized, Setup, which is run once and sets up sensors or devices and starts a serial communication with your computer, and Loop, which is run an infinite number of times and is where your computer reacts to sensors and updates outputs. 

It was also important that we familiarized ourselves with PWM and the difference between an analog signal and a digital signal.

Once we understood the code better, we built our circuit and connected it to the Arduino. 

## Part One- Blinking an LED

The goal of this part is to run test code with our Arduino. First, we built our circuit by connecting our 330 ohm resistor and LED in series and connecting it to pin 13 and ground on the red board. The schematic and circuit are shown in Figures 1 and 2 below. 

<img width="500" height="300" alt="image" src="https://github.com/user-attachments/assets/75be11df-fed8-4b60-81b9-7ce5fae22adc" />


 _Figure 1: Schematic of the Circuit._


<img src="https://github.com/user-attachments/assets/e0a384ca-f1e1-479f-baca-f1f2983b7427" width="400" />



_Figure 2: Circuit with 330 ohm resistor and LED._

Then we connected the completed circuit to the Arduino IDE to make the LED blink. We did this using code that was created for us in the examples tab on the Arduino IDE. When this code ran, it made the LED blink, showing us that our circuit was connected properly. Parts of this initial code will be used in the rest of this lab. The code we used and the modifications made to it are discussed in the results section of this lab. 


## Part Two - Controlling an LED with a potentiometer

For this part, we added a potentiometer to the circuit previously built in step one. 
A potentiometer acts as a variable resistor, changing resistance based on its dial. They pick up an input voltage and transfer different amounts to the circuit, depending on the resistance corresponding to the dial's position. Since a dial is continuous, it is an analog input. The connected pin (A0) reads the potentiometer value and converts it into a digital value, which can be displayed by the program. Arduino uses a 10-bit analog-to-digital converter, so the potentiometer values we were able to read ranged from 0-1023. In Figures 3 and 4 below, you will see the schematic and constructed circuit. 

<img width="500" height="300" alt="image" src="https://github.com/user-attachments/assets/39957395-cabb-4b0b-a0a9-f20ceeca9734" />

_Figure 3: Schematic of Circuit with Potentiometer._

<img width = "500" height = "700" src = "https://github.com/user-attachments/assets/8d1ba1e7-66e5-458c-964b-f54369f035ad" />

_Figure 4: Constructed Circuit with Potentiometer._

After the circuit was built, we rotated the potentiometer to change the voltage output value, and therefore the delay of the LED. We monitored its function using the serial monitor tool on Arduino IDE. This gave us a window showing different values for when it was more delayed versus less delayed. For this, we used the same code as before, but added a new variable "potentiometer" which controls the delay. These changes can be seen in the results section of the report. 


## Part Three - Controlling an LED with a photoresistor

During part three of this lab, we replaced the potentiometer with a photoresistor in series with a 10K resistor. The photoresistor behaves similarly to the potentiometer. It provides a variable resistance and therefore voltage based on the light changes. This voltage output is read by the analog pin and is converted to a digital number between 0-1023. The schematic and constructed circuit are shown in Figures 5 and 6 below.

We wanted to try to have the LED act as a night light. That is, it only turned on when there was little light. To do this, we read the values from the photoresistor and had the Arduino only turn on the LED when the values corresponded to a dark room.

<img width="500" height="300" alt="Screenshot 2026-02-22 at 10 03 51 PM" src="https://github.com/user-attachments/assets/a48601bb-a99b-4804-b02c-216a6b0e9d33" />

_Figure 5: Part 3 Circuit with photoresistor._

<img width = "580" height = "500" src= "https://github.com/user-attachments/assets/847ea377-1f05-416f-a745-d754b192ec72" />

_Figure 6: Completed circuit with photoresistor._


## Part Four - LED dimmer using PWM
 
For the final part of this lab, we used the circuit from part 2 and changed the LED input pin from pin 13 to PWM 5 on our circuit board. We then had the Arduino read the voltage from the potentiometer (values from 0-1023) and map it to a value that the PWM can be (from 0-255). Then we connected the Oscilliscope to the LED pin and adjusted the brightness with the potentiometer. An image of what the addition of the oscilliscope looks like is shown in Figure 7 below. The results shown on the oscilliscope are in the results section of this report.

<img width = " 580 " height = "500" src = "https://github.com/user-attachments/assets/786cd337-7b67-4579-b7b8-c38cd6103eab" />

_Figure 7: Circuit in connection with grey oscilliscope pobe._




# Results

### Part 1 Results

For this part, we changed the delay on the circuit until the LED was steady. In order to do this, we decreased the number in the delay() section of the code from 1000 to 9. 9 was the value that resulted in a steady light from the LED. 

```cpp
// the setup function runs once when you press reset or power the board
void setup() {
  // initialize digital pin LED_BUILTIN as an output.
  pinMode(LED_BUILTIN, OUTPUT);
}

// the loop function runs over and over again forever
void loop() {
  digitalWrite(LED_BUILTIN, HIGH);  // turn the LED on (HIGH is the voltage level)
  delay(1000);                      // wait for a second
  digitalWrite(LED_BUILTIN, LOW);   // turn the LED off by making the voltage LOW
  delay(1000);                      // wait for a second
}

```
In this code, there are three main sections. Initialization, Set up, and Loop. The initialization part is where a variable is initialized. For this code, the initialization step is pinMode. This tells the arduino what pin is an output. The setup is always done one time in code, and it is at the beginning. In this code, the setup is initializing the pin for the output. Finally, a loop in code is what is run an infinite number of times, usually until a condition is met. Loops always start with parentheses and end with parentheses. The loop in this code runs the program, blinking the light over and over again. 

### Part 2 Results

For part 2 of this lab, we changed the code to include the potentiometer.
To include the potentiometer in the code, we needed to add another initialization. This was added in the loop shown in the code below as "int potentiometer = analogRead(A0). This addition of code tells the Arduino to read the potentiometer values to control the LED, telling the Arduino that the potentiometer is now an input. Once the variable was initialized, it was placed in the delay() to tell the delay to rely on the potentiometer's input. This can be seen in the code below.

```cpp
// the setup function runs once when you press reset or power the board
void setup() {
  // initialize digital pin LED_BUILTIN as an output.
  pinMode(LED_BUILTIN, OUTPUT);
}

// the loop function runs over and over again forever
void loop() {
  int potentiometer = analogRead(A0); //reads the potentiometer

  digitalWrite(LED_BUILTIN, HIGH);  // turn the LED on (HIGH is the voltage level)
  delay(potentiometer);                      // wait for a second

  digitalWrite(LED_BUILTIN, LOW);   // turn the LED off by making the voltage LOW
  delay(potentiometer);                      // wait for a second
}

```


### Part 3 Results

For part 3, we kept the code from part 2 initially and tested how the potentiometers' values correlated with light input. We used a phone flashlight and a black jacket to change the values. The value read when the jacket covered the resistor was 34. The value read when the flashlight is shining on the photo resistor is 1020. The brighter it was, the higher the values got, and the darker it was, the lower the values got. 

After we saw the range of values, we decided that 300 was a value that was output when light conditions were low enough to need a night light. We input this value into the if-else statement and tested the circuit. The LED stayed off with the lights on and turned on when the light was turned off so we say we created a successful night light!

```cpp
// the setup function runs once when you press reset or power the board
void setup() {
  // initialize digital pin LED_BUILTIN as an output.
  pinMode(LED_BUILTIN, OUTPUT);
}

// the loop function runs over and over again forever
void loop() {
  int sensorValue = analogRead(A0); //reads the photoresistor

if (sensorValue < 300 ) {
  digitalWrite(LED_BUILTIN, HIGH);  // turn on the LED on when dark

} else {
  digitalWrite(LED_BUILTIN, LOW);  // turn off the LED on when bright
} 
 delay (9);
}

```
### Part 4 Results

The photoresistor output values ranged from 0-1023, which were not compatible with the PWM pins' capability in reading 0-255. This prevented the photoresistor from being used effectively to instruct the LED how to behave. We inserted a mapping function into our code to transcribe these values, making them compatible. 

```cpp
// the setup function runs once when you press reset or power the board
void setup() {
  
  pinMode(5, OUTPUT); //Initialize PWM pin 5 as an output.
}

// the loop function runs over and over again forever
void loop() {
  int sensorValue = analogRead(A0); //reads the potentiometer

map(sensorValue, 0, 1023, 0, 255)

  digitalWrite(5, HIGH);  // turn the LED on (HIGH is the voltage level)
  delay(sensorValue);                      // wait for a second

  digitalWrite(5, LOW);   // turn the LED off by making the voltage LOW
  delay(sensorValue);                      // wait for a second


}

```
The results read on the oscilliscope are shown in Figures 8 and 9 below.

<img width = "580" height = "500" Src = "https://github.com/user-attachments/assets/3b1b4f21-a666-4f73-9f51-334cdd01bca8" />

_Figure 8: Oscilliscope reading when the brightness was increased._

<img width = "580" height = "500" Src = "https://github.com/user-attachments/assets/6df86d86-2ab3-40c7-9be7-570111c22f6f" />

_Figure 9: Oscilliscope reading when the brightness was decreased._ 





# Discussion 
* **What Does the Blink Program Do?**

The blink program initializes the Arduino and uses code to make an LED blink on and off with a delay. 

* **What are the major sections of the computer program, and what does each section do?**

The major sections of the computer program are setup and loop. The setup section tells the Arduino which pin is an output. The loop is what blinks the LED.   

* **Your LED flashes with a delay from the uploaded code. Decrease this delay (after both write instructions) until the LED just stops blinking—that is, until the light is still blinking but appears to stay constantly illuminated.**  

We decreased the delay in increments, starting by moving from 1000 to 500, to 100, to 10, to 9. At 9, the LED appears to stay constantly illuminated.  

**a.** What is the value of your delay now? 

Our delay is at 9.  

**b.** What field may this “persistence of vision” play a greater role in? 

LED Screens. Which are used in a lot of the devices we use every day.

**Discuss this further in your lab report.** 

Watching a movie has a lot of flashing screens. A movie frame rate is 24 frames per second (fps). The general population can’t distinguish the difference between this and 120 fps. Movie watchers or creators think 120 fps is the best. 60 Hz is what typical screens are at.  

**d.** Having a delay of 9, the period is 18 ms, the frequency is 1/18, which is 0.055 kHz = 55 Hz. 

* **What is the difference between an analog and a digital signal?**

Analog signals are continuous waves. They mostly occur in real life scenerios such as Sound Waves or a traditional analog clock throughout the day. 
Digital signals are discrete values and represent information in a binary code (0s and 1s). Examples of digital signals could be a digital clock or control signals in the circuits we built.

* **What happens to the Serial Monitor Refresh rate as you move the potentiometer to control the LED blinking time?**

Changing the potentiometer changes the length of the loop, which can change the amount of time between the blinks. 

* **Does the LED turn on immediately after blocking the light? What about when you remove the object blocking the light? Does the LED turn off immediately? Why?**

No, the LED turns on after it runs the delay and begins a new loop. For the program to input the new sensor readings, the loop has to run through all delays in the loop. When the object is removed, it turns back off after a delay due to it again running the loop.  

* **Connect the oscilloscope to the LED pin and observe and record what happens to the signal and the LED brightness when you turn the knob of the potentiometer**

As the potentiometer values increase, the brightness increases, as well as the width of the pulse. As the potentiometer values decrease, the brightness and width of the pulse decrease. We are modulating the pulse width; the frequency and period remain the same. 

# Conclusion

This lab provided valuble hands on experience with microcontrollers, coding, and simple circuit building. With the growing necessity of electronics in modern society, these skills will be valuable in any engineering discipline we decide to pursue. We also learned important concepts like the difference between analog and digital signals, PWM, and more physical things like sensor integration. These concepts required us to think hard and unwrap intricate ideas, a skill that practice in will always be valuable. As BAE 305 progresses, we are becoming more confident in building simple circuits and understanding electrical concepts.  
