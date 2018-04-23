### Introduction
2-way Motor && 16-way Servo Drive Shield is a compatible with Arduino UNO R3 and ESPduino development board. This module can be inserted directly into the Arduino UNO and/or ESPduino. But if using ESPduino, you can develop quickly and conveniently a tank/car chassis controlled by WiFi. More details, please see the following link: http://www.smartarduino.com/view.php?id=94895.

This driver shield can control 2-way DC motor (4.5~18v) and 16-way servo (5-18V),  which is very suitable for the control of mobile robot with robotic arm. This board is designed by using L293DD, which can drive directly 2-way DC motor or 1-way stepping motor. Its max current can be 1.2A.

16-way servo is controlled by IIC interface on the board.
The IO interfaces is used as the control interface for Arduino UNO and ESPduino. Thus, just the four ports D6, D7, D11, and D12( as for ESPduino, it is D12, D13, D3, D1) is defined as PWMB ( speed for motor B), DIRB (the turn direction for motor B)PWMA(speed for motor A), andDIRA ( the turn direction for motor B). The humanized design is used the power switch, which can make one on/off the power conveniently.

The board can directly be used to control the intelligent robot by Bluetooth (pre-server) and/or WiFi. More details, please visit:
http://www.doit.am; www.smartarduino.com, www.vvdoit.com

### Specifications
* POWER:
* Power for motor(VM): 4.5V～36V, can power separately;
* Power for servo(VIN): 5～18V, can power separately;
* How to use power connection: very important!
  * If short VM and VIN, only can control the motor with 6-18V;
  * If short VS and VIN, only can control the servo with 6-18V;
  * If short VM and VIN, and short VS and 5V, then CAN control the 2-way motor (with 6-18V) and 16-way 5V servo at the same time.

* Working Current Io：≤1.2A;
* Max power consumption:4W（T=90℃）;
* Input for control signal: High level: 2.3V≤VIH≤VIN; low level: -0.3V≤VIL≤1.5V
* Working temperature: -25℃～＋125℃;
* Driven mode: double big power H bridge driver;
* Weight: about 46g

![](https://ae01.alicdn.com/kf/HTB1XcdedOjQBKNjSZFnq6y_DpXaa.jpg)

### manual: [download](https://github.com/SmartArduino/ESPboard/blob/master/DataSheetforMotorServo.pdf)
### servo test: [download source code](https://github.com/SmartArduino/ESPboard/blob/master/ServoControl.zip)
### Applications
* with ESPduino board
![](https://ae01.alicdn.com/kf/HTB1HvVINpXXXXaqapXXq6xXFXXXs/223777264/HTB1HvVINpXXXXaqapXXq6xXFXXXs.jpg?size=86720&height=700&width=700&hash=5f105a7a0ee5ecf7f1b2c30c76c25722)

* with Arduino board
![](https://ae01.alicdn.com/kf/HTB1J93ESXXXXXcJXpXXq6xXFXXXU.jpg?size=199133&height=800&width=800&hash=0637050b95dfe034a8d3e8d6653d8635)

* with DT-06 wifi board
![](http://vvdoit.com/doit-wifiblutooth-robotic-controller-kit-servo-motor-driver-board-dt-06-serial-wifi-hc-06-bluetooth-module-for-arduino-p1292058.html)

### [how to buy](http://vvdoit.com/original-doit-2-way-motor-16-way-servo-shield-board-compatible-with-arduino-for-mobile-robot-arm-p1292383.html)

### Reminder
 * If short VM and VIN, only can control the motor with 6-18V;
  * If short VS and VIN, only can control the servo with 6-18V;
  * If short VM and VIN, and short VS and 5V, then CAN control the 2-way motor (with 6-18V) and 16-way 5V servo at the same time.