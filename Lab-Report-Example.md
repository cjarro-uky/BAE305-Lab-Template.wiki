# Laboratory Report for Lab 1 of BAE305 Spring 2024
# Lab 1 – Well-Equipped
* By: 

# Summary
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
This section deals with the method for obtaining your results. Make sure to be clear and concise such that a student next year can replicate the laboratory. How did you test the system to get your results.
* To measure the equivalent resistance we placed the DMM in terminal X of R1 and terminal X on R3.
* To measure the capacitance of the capacitor we used the DMM in mode X.


# Results
The results obtained for Part 1 of this lab are shown in the table below.

**Table 1. Series Resistance Values**
|Resistance (&Omega;)|Measured Voltage Drop (V)|
|----------|----------|
|1000|1.197|
|2200|2.670|
|5100|6.125|

The measured current through the resistors was 1.23mA
   
2. The results obtained for Part 2.1 of this lab are shown in the table below.

**Table 2. Measured Currents**
|Current Label|Current Measured (mA)|
|----------|----------|
|I<sub>1</sub>|1.83|
|I<sub>2/3</sub>|0.18|
|I<sub>4</sub>|0.00165<sup>***</sup>|
|I<sub>5</sub>/I<sub>L</sub>|1.65|

<sup>***</sup>Designates the value measured after switching the ammmeter to &mu;A


3. The results obtained for part 2.2 of this lab are shown in the table below.

**Table 3. Voltage Comparisons**
|Voltage|Measured Voltage (V)|Calculated Voltage(V)|
|-----------|----------|----------|
|V<sub>1</sub>|8.43|8.601|
|V<sub>2</sub>|3.555|3.924|
|V<sub>3</sub>|3.555|3.608|
|V<sub>4</sub>|3.555|3.63|


**Table 4. Power Calculations**
|Circuit Element|Calculated Power(mW)|
|----------|----------|
|Source|2.196|
|R<sub>1</sub>|1.54|
|R<sub>2/3</sub>|0.6399|
|R<sub>4</sub>|0.05830|
|R<sub>5</sub>|5.865|

4. The results obtained for part 2.3 of this lab are shown in the table below.

**Table 5. Thevenin & Norton Equivalents**
||Measured Value|Calculated Value|
|----------|----------|----------|
|V<sub>th</sub>|9.69V|9.518V|
|I<sub>n</sub>|2.60mA|2.505mA|
|R<sub>th</sub>|3745&Omega;|3799&Omega;|



# Discussion
Answer every the lab questions in this section. You should do it within a written paragraph like the next one.

We were able to measure all the resistors and found out that only R5's value was not whithin the tolerance as shown in table X

Did you make any design decisions that had an impact on the results? How did they impact the results? What do the results mean?

Think about the lab exercises and make any interesting observation or analysis in this section too. Show that you learned something in this lab.

# Conclusion
Summarize what your aim was, what you did and what were the most important results. If you have any ideas or feedback about the lab you can propose them here (no complaints).

In summary, we measured the resistance using the DMM we found out that most of the resistors fell within the tolerance.
We also used a sensor and an Arduino controller to read a physical value. The error was acceptable/ too large. I think the resistance and capacitance measurements were long and repetitive, a better use of this time would have been to use the mathematical options of the oscilloscope.