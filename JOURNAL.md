## December  19  -   3.5 hour
### Doing a bit of research 
So I went online and did a bit of research about how does an Drone works and what things do we need onto it for a proper controlee . I got to know that we will need an IMU(for 6 axis acceleration calculation   ) and a barometer ( for altitude calculation)  then for the MCU I went with ESP32-S3-WROOM-1 as it has built in Bluetooth then ESP32 works on 3.3V so a 3.3V voltage regulator but motors needs 5v and battery will only deliver 3.7V , So a step up Voltage regulator to 5V then we can't connect motor directly to the esp32 so we will need to make an amplifier circuit for each motor. then after that I finalized the components then I finilized each component 
IMU :- MPU-6050
Barometer :- BMP280
3.3V Regulator  :- AP63203WU
5V Regulator :- MT3608
amplifier (MOSFET):- AO3400A
<img width="552" height="850" alt="ao3400a-pnp-transistor-30-v-f41537c2" src="https://github.com/user-attachments/assets/2eb1db1d-fcf0-47c1-9cc7-5d1dbd2852e9" />
