# The freeDSP_POT-MPX-6 wiki  
This board expands the availability of POTs to double.  So you can use 6 control pots on your ADAU1701.
![Using](https://github.com/freeDSP/freeDSP_POT-MPX-6/blob/main/SOURCES/IMAGES/AUX-MPX_ClassicSMD.JPG?raw=true)  
A photo of using with FreeDSP Classic SMD A/B (https://github.com/CyberPit/FreeDSP-FreeDSP_SMD_AB)  


## Schematic Circuit Diagram  
![Schematic](https://github.com/freeDSP/freeDSP_POT-MPX-6/blob/main/SOURCES/KiCAD/AUX_MPX_Schematic_0v2.png?raw=true)  
  
## How does it work?
A cyclic reading operation and using the Sample & Hold technique to update AUX-ADC data simultaneously.  

![AUXADC_SampleTiming](https://github.com/user-attachments/assets/223a0205-5ddd-4922-a92c-0beacc761270)

AUX-ADC data will be sampled when the magenta or green traces stay HIGH. The sampled data will hold its value at the trace falling down to LOW. Repeating this operation alternatively will enable reading two pots with one AUX-ADC.


## PCB Design  
A KiCAD design file archive is attached [here](https://github.com/freeDSP/freeDSP_POT-MPX-6/tree/main/SOURCES/KiCAD)  
  
Various pot layouts are possible...
![AUXADC_MPX_Available-POTs](https://github.com/user-attachments/assets/873d0e36-c2c2-4e1f-b75c-3d968a818be4)  

 
## [Sample SigimaStudio Projects](https://github.com/freeDSP/freeDSP_POT-MPX-6/tree/main/SOURCES/SigmaStudio)  
* [Acquisition Timing Evaluation Project](https://github.com/freeDSP/freeDSP_POT-MPX-6/blob/main/SOURCES/SigmaStudio/AUXADC-MUX_Evaluation.dspproj)  
<img width="927" alt="AUXADC_POT-MUX_SubProject" src="https://github.com/user-attachments/assets/45ec4dd0-d38e-4bbd-9b84-3f87a1f6fc3e" />  
  
  
* [6 Bands EQ Project](https://github.com/freeDSP/freeDSP_POT-MPX-6/blob/main/SOURCES/SigmaStudio/AUXADC-MUX_Sample1-GEQ.dspproj)
* Variable Crossover Frequency Channel Divider

