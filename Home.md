# STC15W201S or STC15W204s Servo Tester

[Youtube video](https://youtu.be/PeiHmFXbdEg)

This is an experimental servo driver I built to learn more about the internals of this 8051 based mcu. The program is written for the SDCC compiler. It uses the 16 bit timer2 for creating the servo pulses. Since this mcu doesn't have an AD converter the pot position is read using the mcu comparator to monitor the discharging of a capacitor. The program was developed using the 16 pin STC15W204s which has 4 k of memory. This allowed some serial print routines to display the debug and calibration info. It works pretty well but I'm not claiming it's a great servo tester. It's just a learning exercise.

 Timer 2s only mode is 16 bit auto reload. When the timer is running and you write to it's TL2 and TH2 registers, the values are written to it's reload registers .It is set to generate interrupts when it rolls over from 65535 to 0 . When the rollover happens the timer is loaded from the reload registers. So if the timer is running and you write to its count registers your setting up the values that will be loaded when the next overflow occurs.
 To generate the servo pulses I used a bit flag that gets toggled on every overflow/interrupt. If flag = 0 then set the servo line low and put the servo pulse width value into the TL2 and TH2 registers. This makes the line to the servo low to start the 20 mS interval between pulses. On the next interrupt, the bit flag will = 1 and the servo line will be set to high to start the pulse that drives the servo position. The value of the 20 mS interval will be written to TL2 and TH2. When an interrupt occurs it reloads the registers with the values you wrote in the last interrupt so even though you may be starting a high pulse your writing the length of the next low pulse and vice versa.
 
 The timer can be set to  increment on the cpu clock or the cpu clock divided by 12. I used a cpu clock of 12 megaHertz and the divide by 12 option. So the timer increments every 1 uS (.000001 seconds). I was aiming for high servo pulses of between 750 uS and 2250 uS or a span of 1500 uS. So the timer values for the high pulse should be between (65536 - 750) and (65536 - 2250). You have to subtract from 65536 because it's a count up timer.  To get the 50 Hertz rate of pulses the timer value should be (65536 - 19000) to get the 19 mS period. I used 19 mS to compensate for some of the high pulse length. It's close enough.
 
 To read the pot position a .2 uF capacitor is charged through the pot. Its then discharged through the pot while the voltage is monitored by the CMP+ pin. It's compared to the BGV (band gap voltage) which is selected as CMP-. When CMP+ drops below CMP- a flag is set. The flag is poled in a while loop that increments a counter until the flag is set. The result is a 16 bit count. The BGV voltage is not specified in the English data sheet. It's only mentioned in the comparator section. From other mcu data sheets I think it might be around 1.2 Volts but that's just a guess. 
 
 The 16 bit value you get from reading the pot needs to be mapped to the 1500 count range needed for the timer 2 registers. To do this I used the Arduino map function shown on the Arduino website. It uses long variables and it's the routine that eats up most of the 1 K of memory.

Since the foreground task has to write to variables used by the interrupt routine, the interrupt routine sets a flag at the start of the 19 mS low pulse. This allows the foreground program to do the time critical read pot routine without being interrupted. The 2 byte servo pulse length variable is then updated. As long as the read pot length doesn't take to long the variable will be updated without being interrupted. The math for the capacitor charging is:

R = 10K = 10000 ohms

C = .2 uF = .000 000 2 Farad

10000 * .0000002 = .002 seconds

5 * .002 seconds = .010 seconds or 10 milliseconds

That's the amount of time needed to make sure the cap is fully charged.


![Pot Cap](https://github.com/Rick-100/STC15W201s-servo-tester/blob/main/Images/pot_cap.png)

I've also included a program that's used for reading the pot and sending the results out the software serial port at 2400 baud. This is used to adjust the values in the map function call so the value returned is between 0 and 1500. You need this since the values returned from reading the pot depend on your actual capacitor and variable resistor values. You could also just use trial and error. In the line:

conv_val = map((long)pot_val,0, 1750, 0, 1500); //dev board 

adjust the 1750 value until you get the desired servo travel. 
 
  I had a lot of problems with servo jitter when I was using my development board. I think the problems are caused by the routing of the power wires to the servo. The final version I soldered up on a piece of perf board doesn't have any jitter but I did add a 1N5819 diode to buffer the mcu from the power sags caused by the servo. I'm not sure if the diode is needed. I tried bread boarding the circuit but I never could get it to work without extreme jittering.
![Schematic](https://github.com/Rick-100/STC15W201s-servo-tester/blob/main/Images/schematic.png)



