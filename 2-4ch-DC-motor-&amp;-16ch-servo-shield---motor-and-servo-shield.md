## Introduction
When using this 2/4ch motor driver, which can control 2 pcs or 4 pcs DC motors at the same time, and then is also able to control 16 pcs servo. So, it is the best choice to DIY a smart robot car with robotic arm. And now, this board is already at our shop www.vvdoit.com. 
![https://ae01.alicdn.com/kf/HTB1dXUoKbSYBuNjSspiq6xNzpXaH.jpg](https://ae01.alicdn.com/kf/HTB1dXUoKbSYBuNjSspiq6xNzpXaH.jpg)

Order: [2/4ch motor & 16 servo shield](https://www.aliexpress.com/store/product/Bluetooth-WiFi-Handle-Robot-Car-Arm-Controller-Kit-for-Arduino-with-UNO-R3-Motor-Driver-Board/1912455_32919521036.html?spm=2114.search0104.3.1.1078e0e1hl4l6P&ws_ab_test=searchweb0_0,searchweb201602_2_10065_10068_5017315_10546_10059_10548_10696_100031_10084_10083_10103_451_10618_5017515_452_10307_5017415_5017215,searchweb201603_1,ppcSwitch_5&algo_expid=2ed9ad91-750b-4c4e-a2ad-8b3727e8ad6c-0&algo_pvid=2ed9ad91-750b-4c4e-a2ad-8b3727e8ad6c&priceBeautifyAB=0), [our shop](www.vvdoit.com)

Alications: [robot tank car](https://www.aliexpress.com/store/product/TS100-Wifi-Handle-Bluetooth-RC-Control-Robot-Tank-Chassis-Car-Kit-for-Arduino-with-UNO-R3/1912455_32921712676.html?spm=2114.12010108.0.0.41e52becHkuZXO)

## Documents and Source code Download
* Document: [download](https://github.com/SmartArduino/DoitCar/blob/master/2-4chMotorDriver.pdf)
* source code included wifi, bluetooth, and ps2: 
  ** 2 motors: [download](https://github.com/SmartArduino/DoitCar/blob/master/sourcecodefor2motors.zip)
  ** 3 motors: [download](https://github.com/SmartArduino/DoitCar/blob/master/3motors.zip)
  ** 4 motors: [download](https://github.com/SmartArduino/DoitCar/blob/master/4motors.zip)
* App: [download](https://github.com/SmartArduino/DoitCar/blob/master/BTcar.apk)
## Features
* Control 2pcs or 4pcs DC motors, and 16pcs servo at the same time;
* Fully compatible with Arduino board;
* Fully support WiFi DT-06, Bluetooth HC-05, or HC-06, and the PS2 handle;
* It is the best choice to DIY smart tank car chassis, or robot arm.
* Can search the item by AliExpress, Amazon, and our site.
## Usage：
* This board can remote control the 2wd/4wd car by using our WiFi module DT-06, or Bluetooth, and PS2;
* Note that, for WiFi and Bluetooth version, needs APP to control the car, and now, the app is just for Android;
* This board can drive 3-5kg load.
* Fully compatible with Arduino, which can directly insert UNO board.
## Specifications：
* 16ch servos and 4ch DC motor driver board, which use TB6612 to drive 4ch DC motor, and PCA9685 is used to control 16ch servo.
* Having Arduino UNO I/O pins;
* Max power 15V/DC;
* Having Bluetooth and WIFI interface;
* Have PS2 interface;
* 4 DC motor driver, and the single max current is 1.2A(mean)/3.2A(peak);
* 16ch servo, and the jumper to change the servo and motor working voltage:
* Input power：
     ** Motor power（VM）：4.5V～36V,can work separately;
     ** Servo power（VIN）：5～18V, can work separately;
* Work separately
    ** Cut off VM and VIN,(separately control motor, 6-36v);
    ** Cut off VS and VIN, (separately control servo, 6-18v);
    ** Short VM and VIN, short VS and 5V, to control motor（6～18V） and servos (5V).

## Note

* Prohibit inversion for the power positive and negative, or will built out the boar.Same as the WiFi module, Bluetooth, and PS2.
* When using PS2, please put put the "PS2X_lib" to the libraries of Arduino.


