# Laboratory Report for Lab 1 of BAE305 Spring 2024
# Lab 1 – Knowing Your Instruments
* By: Noah Gallegos, Kylar Kromer
Submitted: 2/3/2025

# Summary
Lab goal; The objective of this lab was to become familiar with the use of common electrical components and circuit analysis tools. The equipment utilized included digital multimeters, oscilloscopes, function generators, and direct current power supplies. We explored the functions and capabilities of these devices to enhance our understanding of how they can be used to measure resistance and capacitance. For instance, the digital multimeter (DMM) has an internal mechanism that allows it to read only the root mean square (RMS) value of an AC voltage signal. With this newfound knowledge, we were able to verify the factory specifications of resistors and capacitors. From our efforts, we found that some of our resistors were not within the min and max values.

# Materials
List materials used in the lab (not the testing equipment, but that used to build the lab project)
4 Resistors, 4 Capacitors

# Assembly Procedures
Provide basic summary of steps performed in lab (**Do not copy and paste from lab assignment.**) The important part here is to provide detail that you had to develop in the lab which will be more important in later labs.
You must include Schematics, Engineering Drawings, and Programming if appropriate in this section.


1. The first step of lab was to measure the real resistance of the four resistors using the DMM. In order to do this, we had to connect the black lead to the "COM" port and the red lead to the "VOhm" port that is directly to the right of the "COM" port. We then selected the "Ohms" setting for the multimeter dial. Then, we placed the leads on each end of the resistor to read the resistance. Below is a picture of measuring the resistance of a resistor:
![image](https://github.com/user-attachments/assets/58a6befb-62f2-4bf3-8204-d12cfdfd0ad3)
Caption: Photo of the reading of the resistance of a resistor using DMM
2. The next portion of this lab requires being able to calculate the the expected resistance, the minimum and maximum values within the tolerance, and also finding the resistance of the cables. The resistance of the cables can be found by setting the dial to "Ohms" and touching the probes of the red and black tips together. Below is an image of the formulas needed to calculate the expected resistance and the range with the tolerance: 
![image](https://github.com/user-attachments/assets/170092e8-2b6c-4cea-a073-68fcd317c9fa)
Caption: Formulas to calculate the minimum and maximum values of the range of a resistor with a given tolerance (in decimal form). 


3. The third step of the lab involves gathering four capacitors and measuring the value of the capacitors. To measure the value of the capacitors, we will use the DMM. First, connect the black and red leads of DMM to the "COM" and "VOhms" output plugs. Then, set the multimeter dial to the ohms setting and press the yellow button located above the dial, this will display the capacitance in Farads. Lastly, touch the two leads to the legs of the capacitor and note the value on the multimeter. Make sure to use the correct settings on the DMM or an error code will show up with a loud beep. A photo of the capacitance of a capacitor being measured is below: 
![image](https://github.com/user-attachments/assets/3fbdcfb2-d473-4c0d-bad1-d50c969567d8)
Caption: Photo of lab member measuring the capacitance of a capacitor
4. You will also need to calculate the expected capacitance and the range of capacitance for the four capacitors. In order to do this, you must look up a capacitor code chart and read the numbers on the capacitor that match the chart. A formula for calculating the range of the capacitance is below: 

5. The fifth step in this lab is to use the D.C. Power Supply to measure the output of the power supply. Make sure to plug in the D.C. Power Supply to and outlet and click the power on switch on the back. Next, using the two toggle scrolls that control the voltage and current, set the values to the desired values. For this lab, we will be using the lowest current setting (0.250A) and multiple voltages: +1.5V, +7.0V, +12.0V, 3.3/5.0V, and 12V. To connect the D.C. Power supply and the DMM, you must connect the black and red leads of the multimeter to the "COM" and "VOhm" ports and connect the leads (black to black, red to red) of the DMM to the probes from the D.C. Power Supply by using the clamps. To test the first 3 voltages (+1.5V, +7.0V, and +12.0V) you must have the red and black leads of the D.C. Power Supply plugged into the DC supply. Then, set the current to 0.250A and the voltages to the desired values. A photo below shows the setup and connections: 
![image](https://github.com/user-attachments/assets/1f8dc5cb-db57-4578-870d-ca9d50e6510c)
Caption: Photo of the connection between the DMM and the D.C. Power Supply. 
6. The last portion of this lab deals with the function generator, oscilloscope, and the DMM. First, make sure to plug both the function generator and oscilloscope into the outlets and power them on with the switch. After this, using the breadboard and a 10k ohm resistor, connect the resistor to the output of the function generator and set the function generator to produce a 2kHz sine wave of maximum amplitude. Photos below show the overall connection and the function generator. First, you will need to use the cursors to make the sine wave readable. After this is complete, you will measure the amplitude and frequency using multiple methods. 
    a. the first method includes counting the sqaures that show up on the oscilloscope to gather the total amplitude and voltage. 
    b. the second method involves using the cursors. To do this, using the scroll toggles, scroll until the peak to peak line is shown, and chart that down. Then, complete this process using the horizontal scroll. 
    c. Use the measurement button that will give both the frequency and amplitude to be written down. 
    d. Use the DMM. In order to do this, connec

7. Test out altering the frequency and amplitude of the sine wave and chart down the results. 
# Test Equipment
1. Fluke 87 V DMM
2. Oscilloscope Tektronix TS2012
3. Function Generator
4. Power Supply

# Test Procedures
This section deals with the method for obtaining your results. Make sure to be clear and concise such that a student next year can replicate the laboratory. How did you test the system to get your results.
* To measure the equivalent resistance we placed the DMM in terminal X of R1 and terminal X on R3.
* To measure the capacitance of the capacitor we used the DMM in mode X.


  
   
# Test Results
The results obtained for step 1 and step 2 of this lab are in the photo of the table below: 

![image](https://github.com/user-attachments/assets/5da1d38e-8a84-4706-97b3-4ad9608ca4a7)
Caption: Table that reads the color code of resistor, expected resistance, minimum and maximum values within tolerance, measured resistance, and if the resistor was within the range or not. 

The results obtained for the capacitance of the four resistors (results from steps 3 and 4) are in the table below: 

![image](https://github.com/user-attachments/assets/f5629a8c-9629-4b9c-9c50-5690c72611a6)
Caption: Table that includes the capacitor number, capacitor expected value, range of capacitance, and the measured value of the capacitor.
 
The results for the fifth step of the procedure that involved using the D.C. Power Supply are listed below in a table format: 

![image](https://github.com/user-attachments/assets/d0c8f92a-a644-46b0-a517-d197756cd028)
Caption: Table 3 includes the current, voltage on the power supply, and the voltage read by the DMM. 

The results for the sixth step of the procedure that involved the oscilloscope and function generator are listed below in the table:
 
![image](https://github.com/user-attachments/assets/079b0fbd-25cf-4a46-bd19-c2499865e8c1)
Caption: Table four shows the four different ways to find the amplitude and frequency of the function generator output, using multiple methods. The DMM reads the output voltage in RMS. The formula for RMS voltage is RMS = Vpeak/sqrt(2). 



# Discussion
**Q1:** During our attempt at measuring the voltage via the D.C power supply and using the DMM, our readings were almost exactly if not within ±0.1 of one another. These two instruments agree because the D.C power supply outputs constant voltage and the DMM reads the direct voltage difference.

**Q2:** When using the oscilloscope and DMM simultaneously and comparing their values they both agreed on their voltage values. The reason for that is the both measure electrical signals accurately in their own respected ways. Due to DC not changing over periods of time, the DMM and Oscilloscope should and did output the same voltage values.

# Conclusion
Summarize what your aim was, what you did and what were the most important results. If you have any ideas or feedback about the lab you can propose them here (no complaints).

In summary, we measured the resistance using the DMM we found out that most of the resistors fell within the tolerance.
We also used a sensor and an Arduino controller to read a physical value. The error was acceptable/ too large. I think the resistance and capacitance measurements were long and repetitive, a better use of this time would have been to use the mathematical options of the oscilloscope.