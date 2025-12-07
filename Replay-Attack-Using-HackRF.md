Setup Instructions
Identify the Target Frequency
•	Car key fobs commonly use frequencies such as 315 MHz, 433 MHz, or 868 MHz.

 
<img width="839" height="473" alt="image" src="https://github.com/user-attachments/assets/59398d5a-23bd-41a4-b8b6-c01b1dfb42d4" />


Configure the HackRF
•	Set the frequency to 433.92 to capture the key fob frequency. Then turn on the mode for recording signals and start recording the frequency from the key fob for the lock and unlock. One thing to look out for is to capture the frequency far from the car because once the car catches the frequency of the key fob, the attack won’t work because of the rolling codes. 



Unlock:
 
<img width="635" height="571" alt="image" src="https://github.com/user-attachments/assets/c377c33f-df77-4f1e-832e-1611965377df" />



- Lock: 
 
<img width="587" height="561" alt="image" src="https://github.com/user-attachments/assets/e272ceeb-fcc9-487d-8e29-39edb55ccd1e" />


Signal Transmission Settings
•	Switch the HackRF to replay mode and tune the transmission frequency to align with the captured signal's frequency.
•	Replay the captured frequency from the key fob to the car to lock and unlock the car 
 


