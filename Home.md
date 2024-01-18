# BAE305-SP24-Lab1
BAE 305 laboratory 1

# Lab 1. Knowing your instruments
Anastasia Myers, Rebecca Ann Stacy, Lauren Shackleford

01/18/2023

# Summary
In this lab we used a Digital Multimeter (DMM), an oscilloscope (O-scope), a Function Generator (F.G.) and a Direct Current Power Supply (DCPS) to generate and measure several types of electronic signals. The purpose of this was to familiarize students with the equipment we will use in future labs, and to demonstrate how their measurements differ from each other and from calculated values. The lab also introduced students to GitHub. 

# Test Equipment
 - Function generator
 - O-scope
 - DMM
 - Power source
 - Various resistors and capacitors

# Test Procedures
**Part 1** - Comparison of ideal vs. actual resistance using DMM
1. Determine and record the ideal resistance of the resistors given
2. Using the ideal resistance find the tolerance
3. Measure and record the actual resistance 
4. Check to see if actual resistances fall within the found tolerance
5. Repeat for each resistor

**Part 2** - Comparison of ideal vs. actual capacitance using DMM
1. Determine and record the ideal capacitance of the capacitors given
2. Using the ideal capacitance find the tolerance
3. Measure and record the actual capacitance 
4. Check to see if actual capacitances fall within the found tolerance
5. Repeat for each capacitor

**Part 3** - Comparison of power source ideal voltage vs. actual voltage
1. Set power source to required voltage(s)
2. Measure, record and compare ideal output voltage and actual output voltage
3. Repeat for each required voltage

**Part 4** - Comparing measured amplitude and frequency through different methods
1. Set the function generator to its maximum amplitude and a frequency of 2kHz
2. Connect the O-scope and adjust the parameters to observe the produced voltage
3. Using the O-scope, first measure the sine wave by counting the squares on the screen and using the metric they are measuring
4. Again using the O-scope, use the cursor function to measure period and amplitude
5. Again using the O-scope, utilize the measurement function to find period and amplitude
6. Finally, switch to the DMM and measure the voltage, as well as the frequency
7. Compare results from each measurement method

# Test Results
**Part 1**
|Resistor|Expected Resistance|Actual Resistance|Within Tolerance?|
|:---:|:---:|:---:|:---:|
|1|20000Ω|1977Ω|yes|
|2|10000Ω|995Ω|yes|
|3|22Ω|21.9Ω|yes|
|4|3300000Ω|3378000Ω|yes|

**Part 2**
|Capacitor|Expected Capacitance(µF)|Actual Capacitance(µF)|Tolerance|Within Tolerance?|
|:---:|:---:|:---:|:---:|:---:|
|1 (black polarized)|100|97.4|± 2%|no|
|2 (blue polarized)|100|106.4|±2%|no|
|3 (blue non-polarized) |0.01|0.0103|±10%|yes|
|4 (yellow non-polarized)|0.001|0.00129|±10%|no|

**Part 3**


# Discussion
**Discussion Question 1** - Did the power source and measured voltage agree?

The instruments do not agree with each other, they display different voltage measurements. The measurements taken from the outputs that only put out 3.3V, 5V, and 	12V experience a larger ideal vs. actual voltage difference. The difference in ideal voltage compared to 	actual voltage may be because of unmeasured internal resistance or errors within the 	power supply. 

**Discussion Question 2** - Do the methods for measuring amplitude and frequency agree?

The DMM measurement differs from the other methods, as the DMM measures true RMS (root mean squared) which equals the peak voltage divided by the square root of 2 while the other methods measure only the peak voltage.  

Reducing the amplitude of the function generator causes the measured voltage to be reduced. Decreasing the number of hertz that the function generator is outputting causes the period of the output wave to increase. The O-scope and DMM respond. Each of the devices has its limit that will eventually be reached.

# Conclusion
In this lab I became more comfortable with the O-scope, the function generator, and the DMM. The lab also taught me why measurements from different instruments differ from one another as well as from calculated values. I am also now comfortable with GitHub for future labs and classes. 
