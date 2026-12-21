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

## December  20  -  4.5 hour
### finalizing  the schematics (adding the IMU ,Barometer, motor amplifier circuit )
So first I added the IMU "MPU-6050" then I made it's required circuit <br> <img width="337" height="411" alt="Screenshot 2026-12-21 205943" src="https://github.com/user-attachments/assets/9adbbc2c-89aa-45b5-a17d-4af39e50b046" />
<br> 
then after that I made the Barometer circuit <br><img width="241" height="277" alt="image" src="https://github.com/user-attachments/assets/928173ce-5a16-4728-b397-b993530d4b08" />
<br> Now it was for make the motor amplifier circuit . I had to do some more research regarding the proper circuit design with the N-channel logic-level trench MOSFET "AO3400A" then after finalizing that I made 4 set of the circuit and added roper labels onto it and this is how it looks <br><img width="636" height="462" alt="image" src="https://github.com/user-attachments/assets/b811d238-1d12-4875-8701-38f4368520df" />
<br>
then I updated the ESP32 with all the new connections and this is how it looks <br> <img width="336" height="392" alt="image" src="https://github.com/user-attachments/assets/69add496-2ea7-4f8d-99c5-b9590f54a8b2" />
<br>

## December  20  -  4.25 hour
### Making the PCB layout 

So I started making the layout for the PCB , first I organized all the components to it's connected circuit then I started placing them up onto the layout starting with USB-C and the ESP32 module then I placed the 2 Voltage regulator and other components one by one at the end after few alteration , I made sure that there is enough space for proper and clean routs then I added a text logo and connecting holes and this is how the PCB looks <br> <img width="577" height="667" alt="Screenshot 2026-12-21 211841" src="https://github.com/user-attachments/assets/bdc544d0-93a8-4e96-8ec3-f05dbbd736aa" />
 <br><img width="882" height="680" alt="Screenshot 2026-12-21 211936" src="https://github.com/user-attachments/assets/dd5e6e87-39d2-469a-89bf-76531ac5ad68" />
 <br>

## December  21  -  5.0 hour
### Routing the PCB 

So I started routing the differential pair first <br> <img width="547" height="616" alt="Screenshot 2026-12-21 214732" src="https://github.com/user-attachments/assets/3c69bfc1-0e12-4665-8130-24300c7cbf88" />
<br>
then I routed all the circuits connected it with proper 5V power and checked each connections and this is how the PCB looks now <br><img width="802" height="755" alt="Screenshot 2026-12-21 215651" src="https://github.com/user-attachments/assets/5239fee1-95c8-4f81-8efc-8c615e1fa3f4" />
<br>
and then at the end I connected everything to the ESP32 . I had to make multiple routs changes while I was routing and had to do it in multiple places but ya now this is how the PCB looks <br> <img width="570" height="636" alt="Screenshot 2026-12-21 214248" src="https://github.com/user-attachments/assets/a517b826-659b-494e-a6b8-6832179ce863" />
<br>  <img width="808" height="757" alt="Screenshot 2026-12-21 220204" src="https://github.com/user-attachments/assets/abe221fb-ba89-47ea-80cb-ae11afc89ec9" />
<br>

 ## December  21  -  2.25 hour
### added the Fill zones / solved all the errors and DRC the board 
So First I added fillzone onto the PCB . 3.3V on top and gnd on bottom then one by one I solved all the disconnections first  then I DRC the board and still there were few erros . So I solved them then I removed the fillzone from under the IMU and barometer and near the connection hole and this is how the PCB looks <br> <img width="533" height="593" alt="image" src="https://github.com/user-attachments/assets/76aa8935-c048-40a1-bd13-5ac19e917dca" />
<br> <img width="917" height="757" alt="image" src="https://github.com/user-attachments/assets/957b305f-7ad2-4710-95ee-4d953c642ed8" />
<br>

 ## December  21  -  2.0 hour
###  Making the CAD for the drone

So I designed a basic CAD for my PCB /drone . I designed it simple and light weight while still it could properly connect with the PCB and the motor <br> <img width="1052" height="607" alt="Screenshot 2026-12-21 224414" src="https://github.com/user-attachments/assets/3e375456-8eb3-401a-927a-166bb3865b39" />
<br> <img width="937" height="512" alt="Screenshot 2026-12-21 224428" src="https://github.com/user-attachments/assets/3992a52a-d2e5-4235-9dbc-babd464c39cf" />
<br>

 ## December  21  -  0.75 hour
### added everthing to  github and BOM/README
So I organized ever important file related to the project and pushed it onto github then I made the BOM.csv and then made the proper readme 

<br><img width="1876" height="892" alt="image" src="https://github.com/user-attachments/assets/82fd88fd-540c-4d17-87a8-2175585ce292" />
<br>


### Doing a bit of research  - 3.5 hour
### making the schematics  -   4 hour
### finalizing  the schematics (adding the IMU ,Barometer, motor amplifier circuit )  -  4.5 hour
### Making the PCB layout  -  4.25 hour
### Routing the PCB   -  5.0 hour
### added the Fill zones / solved all the errors and DRC the board -  2.25 hour
### Making the CAD for the drone -  2.0 hour
### added everthing to  github and BOM/README -  0.75 hour
### Total - 26.0  hour
