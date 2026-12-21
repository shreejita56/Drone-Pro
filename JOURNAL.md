## December  19  -   3.5 hour
### Doing a bit of research 
So I went online and did a bit of research about how does an Drone works and what things do we need onto it for a proper controlee . I got to know that we will need an IMU(for 6 axis acceleration calculation   ) and a barometer ( for altitude calculation)  then for the MCU I went with ESP32-S3-WROOM-1 as it has built in Bluetooth then ESP32 works on 3.3V so a 3.3V voltage regulator but motors needs 5v and battery will only deliver 3.7V , So a step up Voltage regulator to 5V then we can't connect motor directly to the esp32 so we will need to make an amplifier circuit for each motor. then after that I finalized the components then I finilized each component <br>
IMU :- MPU-6050 <br>
Barometer :- BMP280 <br>
3.3V Regulator  :- AP63203WU <br>
5V Regulator :- MT3608 <br>
amplifier (MOSFET):- AO3400A <br>
<img width="552" height="850" alt="ao3400a-pnp-transistor-30-v-f41537c2" src="https://github.com/user-attachments/assets/2eb1db1d-fcf0-47c1-9cc7-5d1dbd2852e9" />
<br>

## December  19  -   4 hour
### making the schematics 
So I started making the schematics for the PCB for the Drone . First I make the USB-C connector circuit <br><img width="435" height="485" alt="Screenshot 2026-12-21 181001" src="https://github.com/user-attachments/assets/ba835183-68a4-42da-b752-5315cb704cc8" />
<br>
then I made the 3.3V Voltage regulator circuit with pi-filter and reverse polarity filter as it powers the most important components  <br><img width="1156" height="262" alt="image" src="https://github.com/user-attachments/assets/cc2a5e26-c1f1-45ab-baf8-cebabbefae4d" />
 <br>

then I added connector for the 3.7V battery and a connection circuit of it to the main power line . <br><img width="947" height="272" alt="Screenshot 2026-12-21 181252" src="https://github.com/user-attachments/assets/86e30194-eede-40d3-944d-e8c7ca1b2deb" />
<br>

then I make the boot and the EN switch circuit <br> <img width="407" height="201" alt="Screenshot 2026-12-21 181651" src="https://github.com/user-attachments/assets/169f1e3b-727c-48e7-a536-1a60c2f49b96" />
<br>

then I add the ESP32-S3-WROOM-1 connected the data pins and 3.3V labels added the decoupling capacitors and the LED's <br> <img width="417" height="606" alt="Screenshot 2026-12-21 181919" src="https://github.com/user-attachments/assets/eddc7589-63af-4302-a901-ca903b320714" />
<br> 
<br><br><br><br>
