## Lab 3 - Circuit Analysis
***
### By Julia Parker, Mollye Malone & Nicholas Henry
### January 31, 2019
***
## Summary
The goal of this lab was to better familiarize ourselves with circuit simulation software, circuit construction, and circuit function. This goal was achieved through working through the laboratory exercises, divided into four parts: constructing and simulating a circuit with resistors in series, constructing and simulating a circuit with resistors in parallel, simulating a potentiometer, and through the use of an online program called TinkerCAD Circuits. 
For parts one and two, both currents through the branches of the circuits and voltages across each resistor were read from our built circuit and recorded from our simulations. Our team rotated responsibilities through each part, each of us tasked with either building the circuit, constructing the simulation, or recording data and doing the math required to find the desired readings. For part three, we simulated a circuit utilizing a potentiometer and determined the resistance of each resistor. For part four, we familiarized ourselves with TinkerCAD Circuits by simulating a blinking Arduino.
The outcomes of this lab were varied; parts one and two generating various voltage and current readings (similar in value between the built and simulated circuits), part three generating resistance readings, and part four's only outcome was a working simulation.
All images below were taken by us in the lab setting. 

## Materials
* Breadboard
* Resistors of various resistances: 4.7 kOhm, 220 Ohm, 6.8 kOhm, 2.2 kOhm, 5kOhm, 10 kOhm, 470 Ohm, 3.3 kOhm, and 1 kOhm. 
* DC Power Supply (Model 1301A)
* Wires
* PartSim

## Assembly Procedures
### Part One
1. Using resistors equal to 1 kOhm, 2.2 kOhm, and 5 kOhm construct a circuit so all are in series. Use the DC Power Supply to 10V to the circuit. Assembly should look similar to the image below.
![](https://i.imgur.com/lUDiKzO.jpg)

2. Using PartSim, construct the circuit built above to the exact same specifications. The circuit should look similar to the image below. 
![](https://github.com/mkma246/BAE305-Sp19-Lab3/blob/master/part1.PNG?raw=true)

### Part Two 
1. Using resistors equal to 4.7 kOhm, 220 Ohm, 6.8 kOhm, 2.2 kOhm, 10 kOhm, 470 Ohm, 3.3 kOhm, and 1 kOhm assemble the circuit to the specifications given. Your power source should be set to 20 V. Your circuit board should look similar to the image below.
![](https://github.com/mkma246/BAE305-Sp19-Lab3/blob/master/Part%202.jpeg?raw=true)
2. Using PartSim, construct the circuit built above to the exact same specifications. The circuit should look similar to the image below. 
![](https://github.com/mkma246/BAE305-Sp19-Lab3/blob/master/part2.PNG?raw=true)

### Part Three
The following circuit was constructed in PartSim:

![](https://github.com/mkma246/BAE305-Sp19-Lab3/blob/master/Screen%20Shot%202019-02-07%20at%209.24.44%20PM.png)

1. After opening PartSim, the different circuit parts were chosen by first selecting "Generic Parts" on the left side of the screen.
2. Under generic parts, "Ports" was selected and three GNDs were placed into the program.
3. Next "Sources" was selected, and two DC voltage sources were moved into the program.
4. Within the "Passives" tab, two resistors were chosen to be included in the circuit.
5. After all of the parts were moved into the program, they were placed into their appropriate locations as depicted in the circuit diagram above. 

### Part Four
1. Login to TinkerCAD Circuit and begin a simulation
2. Use the 'Components' dropdown menu to select 'Starters' then 'Arduino'. Finally, select 'Blink' (click 'Blink' once and wait for it to load in your page, it takes a few seconds.)
3. Complete the circuit, then run the starter analog Input. Your simulation should look similar to the image below.
![](https://github.com/mkma246/BAE305-Sp19-Lab3/blob/master/Part%204.jpg?raw=true)

## Test Equipment
* Fluke Multimeter
* PartSim
* TinkerCAD Circuits

## Test Procedures
**For every step below involving a Fluke DMM you should ensure the Fluke DMM is on the correct settings before taking your measurements. Consult the TA if you're unsure of the correct setting.**

### Part One
1. Turn on the power source.
2. Measure the current by breaking the circuit at any point and touching the two tips of the Fluke DMM to either side of the break. Record your results.
3. Reconnect the circuit. Measure the voltage across each resistor by touching the two tips of the Fluke DMM to either side of the resistor in question. Record your results. 
4. Run your PartSim simulation to generate a circuit and voltages at each node. To get the voltage across each resistor, take the difference of voltages on either side of each resistor in your schematic. Record your results. 
 
### Part Two
1. Turn on the power source.
2. Measure the current in each branch by breaking the circuit between resistors and touching the two tips of the Fluke DMM to either side of the break. Record your results.
3. Reconnect the circuit. Measure the voltage across each resistor by touching the two tips of the Fluke DMM to either side of the resistor in question. Record your results. 
4. Run your PartSim simulation to generate a circuit and voltages at each node. To get the voltage across each resistor and the current through each loop, you might have to do some subtraction. Record your results. 

### Part Three
The circuit was constructed in PartSim as described in the last section, and after this was complete, probes were used in the online program to measure the desired values for each resistor. Furthermore, the program was conducted under Transient Response. 

The voltages for each resistor were calculated by taking the difference of the voltage values on each side of a given resistor, and the currents were found using the probe function on PartSim. 

Lastly, the resistances were calculated using the following equation for a potentiometer: Vout=R2/(R1+R2)*Vin.



### Part Four
1. Show your functioning Arduino Blink to the TA to confirm you've constructed it correctly.

## Test Results
### Part One
![](https://github.com/mkma246/BAE305-Sp19-Lab3/blob/master/Screen%20Shot%202019-02-05%20at%207.44.26%20PM.png?raw=true)

### Part Two
![](https://github.com/mkma246/BAE305-Sp19-Lab3/blob/master/Screen%20Shot%202019-02-05%20at%207.44.35%20PM.png?raw=true)
![](https://github.com/mkma246/BAE305-Sp19-Lab3/blob/master/Screen%20Shot%202019-02-05%20at%207.44.42%20PM.png?raw=true)

### Part Three
![](https://raw.githubusercontent.com/mkma246/BAE305-Sp19-Lab3/master/Screen%20Shot%202019-02-07%20at%208.17.58%20PM.png) 
### Part Four
_Approval from TA_

## Discussion Questions
1. The image below is the math used to find the currents through each loop: I2 = I1 - I3, I4 = I1 + I5, I5 = I6 + I7, I6 = I5 - I7, I7 = I5 - I8

2. The following branches have the same voltages: Branch R2-R3 and R4 both sum to 7.05V (measured), while branch R6 and R7-R8 both sum to 4.6V (measured). 

3. Some branches have different voltages because of the amount of resistance they encounter. For example, the branch including resistors R2 and R3 has the same voltage drop as the branch including resistor R4, while the branch including resistor R6 has the same voltage drop as the branch including resistors R7 and R8. These two sets have different voltage drops because the resistor R5 is placed before the R6 and R7-R8 branches. 

4. When the sensor reads 3.63V, R1 is equal to 12.4kOhm.

5. When the sensor reads 0.345V, R2 is equal to 921Ohm.

6. When the sensor reads 1.09V, R3 is equal to 2,996Ohm.

7. When the maximum current is 0.4 mA, the sensor . The actual maximum current for this circuit is 0.394mA.
