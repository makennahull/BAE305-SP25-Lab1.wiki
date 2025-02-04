# Laboratory Report for Lab 1 of BAE305 Spring 2025
# Lab 1 – Well-Equipped: Knowing Your Instruments
* By: Makenna Hull and Leah Moylan
* Date Submitted: February 3rd, 2025

# Summary
The goal of this lab is to learn about the common instruments that will be used in this class. In this lab, we became familiar with the oscilloscope, multimeter, function generator, and direct current power supply. We were also introduced to Github and learned how to operate this online control system. Finally, we created a repository in Github to store the lab reports. This report is stored in this repository as a wiki. We found that almost all resistors and capacitors fell within their tolerances and that the instruments provided results that made sense and agreed with our expected values. 

# Materials
4 Resistors 
4 Capacitors

# Assembly Procedures
For lab one, we followed the following procedures: 

1. We used the Fluke DMM to measure the actual resistance of the four resistors.
- We set the DMM to resistance.
- We placed one lead on each side of the resistor.
- We recorded the measured resistance.
2. We recorded the expected resistance of the four resistors using a resistance color chart.
- We recorded the color code.
- We recorded the expected resistance.
- We calculated and recorded the maximum and minimum values to be within the tolerance.
- We noted any actual resistances that did not fall within tolerance.
3. We measured the resistance of the cables of the Fluke DMM.
- We connected the positive and common leads and recorded their resistance. 
- We subtracted this resistance from our actual resistance values.
- We noted if the new actual resistances still fell within tolerance.
4. We recorded the actual capacitance of the four capacitors using the Fluke DMM.
- We set the Fluke DMM to capacitance.
- We placed one lead on either side of the capacitor.
- We recorded the measured capacitance.
5. We recorded the expected capacitance of the four capacitors.
- We read capacitance values using the numbers on the capacitors and the provided capacitance chart.
6. We measured various voltages on the DC power supply (DCPS).
- We plugged in and turned on the DCPS.
- We set the main output current to the minimum
- We connected the DMM to the cables on the DCPS and measured voltage for 1.5V, 7.0V, and 12.0V on the DCPS.
- We plugged the cord on the DCPS into the 3.3/5.0V spot and measured the voltage for each by flipping the switch on the back of the DCPS. 
- We plugged the cord on the DCPS into the 12.0V spot and measured the voltage.
7. We set up the Function Generator (FG) and the Oscilloscope (Oscope) and measured amplitude and frequency in 4 different ways.
- We connected the leads of the FG to a 10kOhm resistor.
- We set the FG to a 2kHz sine wave and set the amplitude to the maximum.
- We connected the Oscope to the resistor and observed the signal.
- We determined frequency and amplitude through the following four methods: counting squares on the Oscope screen, using the cursors on the Oscope, using the measurement features on the Oscope, and using the Fluke DMM.
- We changed the frequency and amplitude of the FG and observed changes in the Oscope and DMM.
8. We created our lab report on GitHub.
- We created GitHub accounts.
- We created a repository named: "BAE305-SP25-Lab1"
- We initialized the repository with a "README"
- We created our report in the Wiki tab.

# Test Equipment
1. Fluke 87 V DMM
2. Oscilloscope Tektronix TS2012
3. Function Generator
4. Power Supply
5. Computer
6. 10kOhm resistor

# Test Procedures
Additional details for executing the assembly procedures are shown below. Numbering corresponds to the assembly procedures.

6. We measured various voltages on the DC power supply (DCPS).
- We plugged the red lead into the "main output" spot.
- We started with the black lead plugged into the far left spot, then changed its position corresponding to the output voltage we were testing (3.3/5.0V and 12.0V)
- We changed the voltage using the voltage knob.
- We clipped the leads on the DCPS to the leads on the Fluke DMM.

7. We set up the Function Generator (FG) and the Oscilloscope (Oscope) and measured amplitude and frequency 4 different ways.
- We placed a 10kOhm resistor in a breadboard.
- We clipped the leads of the FG to either side of the resistor.
- We connected the Oscope to the resistor by clipping the clamp to one side and connecting the hook to the other side of the resistor.
- Counting Squares: 
     - We brought the sine wave into view using the Sec/Div knob.
     - We counted the number of squares from the bottom of one peak to the top to find 
     the amplitude.
     - We found the frequency by starting at one peak and counting squares to the right 
     until another peak was reached.
- Oscope cursors:
     - To measure amplitude, we pressed the cursor button, made sure it was set to 
     vertical, and adjusted the cursor positions to be at the bottom and top of the 
     waveform. We recorded the displayed amplitude value.
     - To measure frequency, we pressed the cursor button, made sure it was set to 
     horizontal, and adjusted the cursor positions to be at the left and right one one 
     period of the wave. We recorded the displayed frequency value.
- Measurement features:
     - We pressed the measure button and used the knob to select frequency and 
    amplitude.
     - We returned to the main screen and recorded the displayed frequency and amplitude 
     values.
- Fluke DMM
     - 
     - 



# Test Results
The results obtained for step 1.1 of this lab are shown in the table below.

**Table 1: Resistor Values Table**
|Color Code|Expected Value (&Omega;)|Measured Value (&Omega;)|Within Tolerance|
|----------|----------|----------|----------|
|Yellow, purple, green, gold|4.7M|4.69M|Yes|
|Brown, green, black, gold|15|15.1|Yes|
|Brown, grey, brown, gold|180|180.3|Yes|
|Grey, red, red, gold|8200|8220|Yes|
  
2. The results obtained for step 1.2 of this lab are shown in the table below.

**Table 2: Capacitor Values Table**
|Expected Value (&mu;F)|Measured Value (&mu;F)|Within Tolerance|
|----------|----------|----------|
|470|400|Yes|
|1|1.08|Yes|
|0.000022|0.00039|No|
|0.001|0.00145|Yes|

3. The results obtained for step 3A of this lab are shown in the table below.

**Table 3: Voltages from Power Supply Table** 
|Expected Value (V)| Measured Value (V)|
|----------|----------| 
|1.5| 1.48|
|7.0| 7.02| 
|12.0| 11.9| 
|3.3| 3.43| 
|5.0| 5.23|

4. The results obtained for step 4 of this lab are shown in Table 4 and Table 5 below.

**Table 4: Amplitudes and Frequencies of 2kHz Sine Wave** 
|Method|Amplitude (V)|Frquency (ms)|
|----------|----------|----------|  
|"Counting squares"|10|50|
|Moveable cursors on oscilloscope|10|48.4|
|Measurement features on oscilloscope|9.6|48.35|

**Table 5: Root Mean Square (RMS) of 2kHz Sine Wave using 4 methods** 
|Method| RMS(V)| 
|----------|----------| 
|"Counting squares"| 7.07| 
|Moveable cursors on oscilloscope| 7.07| 
|Measurement features on oscilloscope| 6.79|
|Fluke DMM| 7.08|

# Discussion

We were able to measure all four of the given resistors and found out that all of the resistance values were within tolerance as shown in Table 1. The image below shows the resistors we measured. 
!(https://github.com/makennahull/BAE305-SP25-Lab1/blob/main/IMG_7220.jpg)

When measuring the capacitors, we found that all but capacitor #3 were within tolerance as shown in Table 2. When you compare the "Expected Value" with the "Measured Value" in Table 2, you can see that the values read via the fluke DMM agree with the expected value that was found using the capacitance chart. The image below shows the capacitors we measured. 
ADD IMAGE HERE 

Not all capacitors are polarized. However, the polarity greatly affects the measurement you take for the electrolytic capacitor. It must be ensured that the orientation of the capacitor is accurate. If the terminals are not in their proper place, the capacitor will not work properly. 

When measuring the voltage in the power supply using the DMM, the measured voltages are nearly identical to the expected voltages, as seen above in Table 3. This is because the DMM has a high internal resistance. This high resistance allows for an accurate reading of the voltage from the power supply, as it draws a minimal current when measuring the voltage.

During this lab, we used four methods to measure the amplitude and frequency of a 2kHz sine wave of maximum amplitude, as reported in Table 4 above. The instruments measured the amplitude and frequency with minimal discrepancies. These differences are due to the fact that some methods have a higher level of accuracy than others. For example, counting squares will be less accurate than using the measurement feature of the oscilloscope. When looking at Table 5, you will see that the amplitudes of the first three methods were converted to root mean square (RMS) to be compared with the fourth method. This table also helps to show that the instruments agree with each other. 


Did you make any design decisions that had an impact on the results? How did they impact the results? What do the results mean? Think about the lab exercises and make any interesting observation or analysis in this section too. Show that you learned something in this lab. (LEAH IF YOU WANNA ANSWER THIS ?/think we need it that would be swag)


# Conclusion
Summarize what your aim was, what you did and what were the most important results. If you have any ideas or feedback about the lab you can propose them here 

In summary, we measured the resistance using the DMM we found that all of the resistors fell within the tolerance. We measured the capacitance using the DMM and found that all but one of the capacitors fell within tolerance. The error was acceptable/ too large. I think the resistance and capacitance measurements were long and repetitive, a better use of this time would have been to use the mathematical options of the oscilloscope.
