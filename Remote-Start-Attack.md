A remote start attack is recording, replaying, or tampering with signals from a car's remote start system. Vulnerabilities in some vehicles' remote start systems can be analyzed and exploited using HackRF One, a software-defined radio (SDR). In order to increase awareness of the security threats connected to RF-based technologies in contemporary automobiles, this handbook describes how to carry out this assault for research and educational purposes only.



Setup Instructions:

1. Determine the frequency
The majority of vehicle remote start systems use frequencies such as 315 MHz, 433 MHz, or 868 MHz.
To determine the active frequency, push the remote start button while keeping an eye on the RF spectrum.

2. Capture the Remote Start Signal
Set HackRF to the 433.22 frequency.
Turn on the mode for recording signals.
While the HackRF records and saves the signal, press the remote start button.
Either store the recorded data in a replay buffer or as a file on the SD card.

3. Replay the Captured Signal
 Set  HackRF to replay mode.
 Configure the transmission frequency to the same frequency as the captured signal.
Load the previously captured signal into the HackRF.
Observe the car’s response—if successful, the vehicle should start as if the remote command was issued.


<img width="594" height="667" alt="image" src="https://github.com/user-attachments/assets/2a96f521-24ed-431b-aead-6badd1a0927a" />











