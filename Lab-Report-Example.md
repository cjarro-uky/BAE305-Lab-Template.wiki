# Laboratory Report for Lab 1 of BAE305 Spring 2024
# Lab 1 – Well-Equipped
* By: Carlos Jarro and Anna Conda

# Introduction
Lab goal; summary of work performed; summary of outcome
The goal of this lab is to learn ... and ... . We measured ..., ..., using ..., ..., and .... Finally, we created a repository in github to store the lab reports. This report is stored in this repository as a wiki.

# Materials
List materials used in the lab (not the testing equipment, but that used to build the lab project)
4 Resistors, 4 Capacitors

# Methods
## Assembly Procedures
Provide basic summary of steps performed in lab (**Do not copy and paste from lab assignment.**) The important part here is to provide detail that you had to develop in the lab which will be more important in later labs.
You must include Schematics, Engineering Drawings, and Programming if appropriate in this section.

1. What *YOU* did. How *YOU* did it.
2. We solder the resistors to a solder bread board.
- We set the temperature of the soldering iron to 700 &deg;C.
- We tinned the soldering iron.
- We made contact of the soldering iron, the component to be soldered, and some solder. Below is a picture.

![A test image](https://github.com/cjarro-uky/BAE305-SP24-Lab1/blob/main/Cable.jpg)
*Figure 1. Caption goes here*

Or perhaps a nicer smaller, centered image like this (using html):
<p align="center">
<img width=50% src="https://github.com/cjarro-uky/BAE305-Lab-Template/blob/main/LED.jpg">
</p>
<p align="center">
  <em>Figure2. Caption goes here too</em>
</p>


## Test Equipment
1. Fluke 87 V DMM
2. Oscilloscope Tektronix TS2012
3. Function Generator
4. Power Supply

## Test Procedures
This section deals with the method for obtaining your results. Make sure to be clear and concise such that a student next year can replicate the laboratory. How did you test the system to get your results?
* To measure the equivalent resistance we placed the DMM in terminal X of R1 and terminal X on R3.
* To measure the capacitance of the capacitor we used the DMM in mode X.


Include the code you used from the examples like this:
```c++
// the setup function runs once when you press reset or power the board
void setup() {
pinMode(LED_BUILTIN, OUTPUT); // initialize digital pin LED_BUILTIN as an output.
}

// the loop function runs over and over again forever
void loop() {
digitalWrite(LED_BUILTIN, HIGH); // turn the LED on (HIGH is the voltage level)
delay(10); // wait for a second
digitalWrite(LED_BUILTIN, LOW); // turn the LED off by making the voltage LOW
delay(10); // wait for a second
} 
```
Or if you need to include a short piece of code in the same line you can use single back quotes at the beginning `analogWrite(pin, mappedvalue)` and at the end.
# Results
The results obtained for Part 1 of this lab are shown in the table below.

**Table 1. Series Resistance Values**
|Resistance (&Omega;)|Measured Voltage Drop (V)|
|----------|----------|
|1000|1.197|
|2200|2.670|
|5100|6.125|

Include the code you **modified** in this section.

# Discussion
Answer every lab question in this section. You should do it within a written paragraph like the next one.

We were able to measure all the resistors and found out that only R5's value was not within the tolerance as shown in Table X

Did you make any design decisions that had an impact on the results? How did they impact the results? What do the results mean?

Think about the lab exercises and make any interesting observations or analyses in this section too. Show that you learned something in this lab.

To insert an equation use the dollar sign:
To calculate the equivalent resistor we used $\frac{1}{R_{eq}}=\frac{1}{R_1} + \frac{1}{R_2}$

The RMS Value for a sinusoidal function is $V_{pk}*\frac{1}{\sqrt{2}}$

# Conclusion
Summarize what your aim was, what you did and what were the most important results. If you have any ideas or feedback about the lab you can propose them here (no complaints).
