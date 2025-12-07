An ongoing signal at the same frequency as the key fob is sent in order to interfere with the car's sensor and stop the lock/unlock signals from being processed.
Setup Instructions

Identify Your Target Frequency:
Car key fobs typically operate on 315 MHz, 433 MHz, or 868 MHz
Determine the exact frequency your car key fob uses
<img width="406" height="719" alt="image" src="https://github.com/user-attachments/assets/e8de6439-abde-4fe1-92fd-c2ae846678f7" />



Set the Start Frequency, Stop Frequency, and Center Frequency to encompass the target range.
Use a 1 MHz bandwidth to account for potential frequency drift.
Sweep Type:
Select CW Sweep Mode for continuous coverage across the frequency range.
Sweep Bandwidth and Resolution:
Width: 1 MHz ensures thorough coverage.
Step Size: 10 kHz strikes a balance between resolution and efficiency
Optimize Timing:
Hop Rate: Set to 10 milliseconds to ensure quick frequency changes while maintaining consistent disruption.
TX Duration: The higher the value, the longer the transmission disrupts the signal.
Sleep Interval: Set to 1 second for brief pauses, allowing the PortaPak to cool down and prevent overheating.
Enable Randomness:
Jitter: Set to 30 to introduce randomness in timing, making the disruption pattern less predictable.
Maximize Output Power:
Gain: Set to 47 (maximum).
Internal Amplifier: Enable by setting the value to 1.
Operation:
Activate the HackRF PortaPak with the configured settings.
Monitor the effectiveness of the disruption by testing the car key fob functionality.
Adjust settings if necessary to ensure complete signal disruption.

<img width="460" height="855" alt="image" src="https://github.com/user-attachments/assets/707c2607-f7e0-42d8-9a6c-e5787326a7c9" />
