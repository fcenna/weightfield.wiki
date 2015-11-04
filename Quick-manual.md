![Weightfileld2 GUI](https://raw.githubusercontent.com/fcenna/weightfield/master/images/weightfield.jpg)
The [manual ](http://personalpages.to.infn.it/~cartigli/Weightfield2/Manual_files/Manual_Weightfield.pdf) 
of the initial version of Weightfield explains the basics feature of the program 

### To run the program  

1. First insert the values that fit your simulation,  
2. Then push the Calculate Potentials button,  
3. and then Calculate Currents.  
The results of the simulation are shown in the four tabs  
![WF tabs](https://raw.githubusercontent.com/fcenna/weightfield/master/images/wf_tabs.jpg)



### Run Configuration

**Precision**: the program can track every charge, or one every 2, 3...10. For example, if precision = 4, the program tracks 1 every 4 particles.  
**Sampling**: number of samples per second. If Sampling = 100, then the program make time steps of 10 picoseconds  
**Number of MIPs**: number of particles hitting the detector  
**Output File**: The currents are written to a file.  
**Batch Mode*: allows to run many events in a row. If Rand is checked, the impact point is chosen randomly on the detector  
**Impact point and angle**: It allows to select where the particle hits the detector and its angle.  
**Rand**: the position is selected randomly within the strip pitch while the angle is chosen randomly around the Angle value.

### Select Particles
**MIP uniform Q**: the energy deposition is uniform, with 75 e/h per micron  
**MIP non uniform, Qtot = 75*Heigh**t: the energy distribution follows locally a Landau distribution, but the overall number of charges is identical to the case above  
**MIP non uniform, Qtot = Landau**: the energy distribution follows locally a Landau distribution, and the overall number of charges  is taken from the paper S. Meroli, D. Passeri and L. Servoli 11 JINST 6 P06013.  
**Alpha from top (bottom)**: the energy is deposited in the top (bottom) part of the detector for a length given by the Set range value  
**Current Pulse**: the current input to the electronic simulation is given by a current pulse

### Plot Settings
**Draw Electric Field**: superposes to the Potential plot in the Drift Potential tab the line of equal E field.  
**Draw Current Absolute Value**: it draws the current always positive. Note: bipolar signals look strange.  
**Show e/h motion**: it allows to see the position of e/h in the drift  
**No 1D Plots, No 1D & 2D Plots**: No plotting in the Drift Potential and Weighting Potential tabs  

### Currents
**Switch B-Field**: adds a B field to the drift  
**Diffusion**: adds the effect of diffusion at a given temperature  
**Charge Cloud Dispersion**: it turns on charge cloud effects (simplified code)  
**Temperature**: it controls the effect of temperature on the mobility and diffusion  

### Detector Properties:
**Type, Doping Type**: self explanatory  
**Dimensions**: self explanatory (the number of strips needs to be odd)   

### Gain
**Gain**: the value of gain, The requested value has a dependence from VBias which changes the final result  
**Force Fixed Gain**: the value of gain is fixed to the value requested, the dependence from VBias is removed  
**h/e Gain ratio**: the ratio between the gain of the holes and the electrons. If different from 0, the gain becomes rapidly very high due to the avalanche mechanism  
**Gain recess**: the  gain layer is set to be smaller than the electrode by xx micron  

### Voltage
**Bias, Depletion**: self explanatory.

###Electronics:
**ON**: it turns on the simulation, it appears in the tab Electronics   
**Detector Cap**: self explanatory.  
**Oscilloscope**: parameters of the Oscilloscope shown in the Currents and Oscilloscope tab  
**CSA xxx**: parameters of the Charge Sensitive Amplifier shown in the Electronics tab  
**BB xxx**: parameters of the Broad Band Amplifier shown in the Electronics tab
