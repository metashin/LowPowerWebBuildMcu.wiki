Welcome to the LowPowerWebBuildMcu wiki!

# Propose
 1. Low Power For Battery System
     - 1 Years = (365 x 24 Hours) + 4 Hours = 8,764 Hours * 3,600s = `31,550,400s`  
     - 30000mAh / 10 Years = 95.0uA(Max)
     - 1000mAh(AAA Bat) / 5 Years = 6.33uA(Max) 
     - if 70% efficiency 1000mAh * 0.7 / 5 Years = `4.43uA(Max)`

 2. Web Build need Flash Memory.
     - Bootloader check into the flash has flag to notice change.
     - if it changed load the info.
     - or not, 