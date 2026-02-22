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

The goal of this part is to run test code with our Arduino. First we built our circit connecting our 330 ohm resistor and LED in series and connected it to pin 13 and ground on the red board. The schematic and circuit are shown in Figures 1 and 2 below. 

<img width="500" height="300" alt="image" src="https://github.com/user-attachments/assets/75be11df-fed8-4b60-81b9-7ce5fae22adc" />


 _Figure 1: Schematic of the Circuit._


<img src="https://github.com/user-attachments/assets/e0a384ca-f1e1-479f-baca-f1f2983b7427" width="400" />



_Figure 2: Circuit with 330 ohm resistior and LED._

Then we connected the completed circuit to Arduino IDE to make the LED blink. We did this using code that was created for us in the examples tab on Arduino IDE. When this code ran, it made the LED blink, showing us that our circuit was connected properly. Parts of this initial code will be used in the rest of this lab. The code we used and the modifications made to it are discussed in the results section of this lab. 


## Part Two - Controlling an LED with a potentiometer

For this part we added a potentiometer to the circuit previously built in step one. The potentiometer changes the resistance in the circuit resulting in the ability to increase or decrease the brightness or in this lab's case the blinking frequency of the LED. In Figure 3 and 4 below, you will see the schematic and constructed circuit. 

<img width="500" height="300" alt="image" src="https://github.com/user-attachments/assets/39957395-cabb-4b0b-a0a9-f20ceeca9734" />

_Figure 3: Schematic of Circuit with Potentiometer._

<img width = "500" height = "700" src = "https://github.com/user-attachments/assets/8d1ba1e7-66e5-458c-964b-f54369f035ad" />

_Figure 4: Constructed Circuit with Potentiometer._

After the circuit was built we rotated the potentiometer to change the delay of the LED. We monitored its function using the serial monitor tool on Arduino IDE. This gave us a window showing different values for when it was more delayed versus less delayed. For this we used the same code as before, but added in a new variable "potentiometer" which controls the delay. These changes can be seen in the results section of the report. 



## Part Three - Controlling an LED with a photoresistor

## Part Four - LED dimmer using PWM

# Results

### Part 1 Results

For this part we changed the delay on the circuit until the LED was steady. In order to do this, we decreased the number in the delay() section of the code from 1000 to 9. 9 was the value that resulted in a steady light from the LED. 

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
 In this code there are three main sections. Initialization, Set up, and Loop. The initilization part is where a variable is initilized. For this code the initilization step is pinMode. This tells the arduino what pin is an output. The set up is always done one time in code and it is at the beginning. In this code the set up is initializing the pin for the output. Finally a loop in code is what is run an infinite number of times usually until a condition is met. Loops always start with parentheses and end with parentheses. The loop in this code runs the program blinking the light over and over again. 

### Part 2 Results

For part 2 of this lab, we changed the code to include the potentiometer. For this to be successful, we needed to add another initialization. This was added in the loop shown in the code below as "int potentiometer = analogRead(A0). This addition of code tells the arduino to read the potentiometer values to control the LED. Once the variable was initialized, it was placed in the delay() to tell the delay to rely on the potentiometer.  This can be seen in the code below.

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
For this part we used a phone flashlight and a  black jacket to change the photo reisitor values. The value read when the jacket was covering the resistor is 34. The value read when the flashlight is shining on the photo resistor is 1050. The brighter it was the higher the values got and the darker it was the lower the values got. We used these to write the code below to create a night light function for the LED. 

```cpp


```
### Part 4 Results


```cpp
// the setup routine runs once when you press reset:
void setup() {
    pinMode(3, OUTPUT);

  // initialize serial communication at 9600 bits per second:
  Serial.begin(9600);

}
  

// the loop routine runs over and over again forever:
void loop() {
  // read the input on analog pin 0:
  int sensorValue = analogRead(A0);
  // print out the value you read:
  Serial.println(sensorValue);
  delay(1);  // delay in between reads for stability

```

# Discussion 
* **What Does the Blink Program Do?**

The blink program initializes the Arduino and uses code to make an LED blink on and off with a delay. 

* **What are the major sections of the computer program, and what does each section do?**

The major sections of the computer program are setup and loop. The set up section tells the Arduino which pin is an output. The loop is what blinks the LED.   

* **Your LED flashes with a delay from the uploaded code. Decrease this delay (after both write instructions) until the LED just stops blinking—that is, until the light is still blinking but appears to stay constantly illuminated.**  

We decreased the delay in increments, starting by moving from 1000 to 500, to 100, to 10, to 9. At 9, the LED appears to stay constantly illuminated.  

**a.** What is the value of your delay now? 

Our delay is at 9.  

**b.** What field may this “persistence of vision” play a greater role in? 

LED Screens so, movies 

**Discuss this further in your lab report.** 

Watching a movie has a lot of screens flashing . a movie frame rate is 24 frames per second (fps). The general population can’t distinguish the difference between this and 120 fps. Movie watchers or creators think 120 fps is the best. 60 Hz is what typical screens are at.  

**d.** Having a delay of 9 the period is 18 ms, the frequency is 1/18 which is 0.055 kHz = 55 Hz. 

* **What is the difference between an analog and a digital signal?**

Analog signals are continuous waves. They mostly occur in real life scenerios such as Sound Waves or a traditional analog clock throughout the day. 
Digital signals are discrete values and represent information in a binary code (0s and 1s). Examples of digital signals could be a digital clock or control signals in the circuits we built.

* **What happens to the Serial Monitor Refresh rate as you move the potentiometer to control the LED blinking time?**

Changing the potentiometer changes the length of the loop, which can change the amount of time between the blinks. 

* **Does the LED turn on immediately after blocking the light? What about when you remove the object blocking the light? Does the LED turn off immediately? Why?**

No, the LED turns on after it runs the delay and begins a new loop. For the program to input the new sensor readings, the loop has to run through all delays in the loop. When the object is removed, it turns back off after a delay due to it again running the loop.  

* **Connect the oscilloscope to the LED pin and observe and record what happens to the signal and the LED brightness when you turn the knob of the potentiometer**

As the potentiometer values increase, the brightness increases as well as the width of the pulse. As the potentiometer values decrease, the brightness and width of the pulse decrease. We are modulating the pulse width; the frequency and period remain the same. 

# Conclusion

