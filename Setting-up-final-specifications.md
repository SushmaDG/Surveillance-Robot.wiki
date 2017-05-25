## Final specifications

**Size and weight**

* External dimensions (LxBxH)  : 600 x 500 x 300mm or smaller
* Internal storage dimensions      : 250 x 100 x 80mm
* Number of wheels                   :4
* Weight               : 20 kg or lesser
* Ground clearance     : 100 mm


**Speed and performance**

* Speed in rpm               : 150 rpm
* Maximum obstacle height    : 100mm


**Battery and power system**

* Power supply                            : 24 V
* Battery type                            : Li-po
* Voltage                        : 24 V
* Current                           : 20A per motor channel



**Interfacing and communication**

* Control modes                           : Open loop motor driver commands, wheel velocity commands  
* Feedback                                : Optical encoders
* Drivers and API’s                      : 2-channel Motor driver
* Communication                         : Wi-Fi antenna( robot continuously communicates with operator)


**Processor**

* Processor type                            : Raspberry pi 3 Model B
* USB ports                                 : 4
* Network                                   : 10/100 MBPS Ethernet, 802.11n Wireless LAN, Bluetooth 4.0
* Memory                             : 1GB
* Video/ Audio output               : HDMI
* Number of GPIO pins               : 40


**Environmental**

* Operating ambient temperature :
* IP rating                                    : IP 67
* It should satisfy DFM and DFA.
* It should pass the test for sustainability.
* It should follow industrial standards of safety
* It should be designed following the wiring standards.


<div class="page-break"></div>


### Processor

|Processor list|Architecture|Power rating|Memory(RAM)|Speed|Communication|Interface|Video out|No. of cores|
|--------------|------------|------------|-----------|-----|-------------|---------|---------|------------|
|Raspberry pi2 Model B|ARM Cortex A7|600mA(4W)|512MB|900 MHz|Wifi, Ethernet|(40 GPIOs), CSI, DSI UART, I2c, SPI, I2S audio, 3V3, 5v, ground|HDMI, composite video (PAL and NTSC)|4|
|Raspberry pi 3 model B|ARM Cortex-A53|800mA(1W)|1GB|1.2 GHz|Wifi,Bluetooth low energy(BLE)|(40 GPIOs), CSI, DSI port, UART, I2c, SPI, I2S audio, 3V3, 5v, ground|HDMI and RCA|4|
|Beagleboard|ARM Cortex-A7|-|128MB|720 MHz|Serial through RS232, USB|McBSP, DSS, I²C, UART, SPI, PWM, JTAG|DVI-D,S-Video|1|
|Beagleboard x15|ARM Cortex-A15|TBA @ 12V|2048 MiB DDRL|1.5 Ghz|Serial through RS232, USB|7x UART, LCD, GPMC, 1x SPI, 1x I²C, 1x CAN bus|HDMI LCD via Expansion|2|
|Beaglebone|Cortex-A8 + Dual PRU (200Mhz)|300–500 mA @5 V|256MB|720 Mhz|Serial through RS232, USB|4x UART, 8x PWM, LCD, GPMC, MMC1, 2x SPI, 2x I²C, A/D Converter, 2x CAN bus, 4 Timers, FTDI USB to serial, JTAG via USB|Cape add ons|2|
|Beaglebone black|Cortex-A8 + Dual PRU (200Mhz)|210–460 mA @5 V|512MB|1GHz|Serial through RS232, USB|4x UART, 8x PWM, LCD, GPMC, MMC1, 2x SPI, 2x I²C, A/D Converter, 2x CAN bus, 4 Timers|Micro-HDMI, cape add-ons|2|
|Cubieboard|ARM® Cortex™-A8 ARM|5V/2A|1 GB|480MHz|Wifi, ethernet, USB|I2C, SPI, RGB/LVDS, CSI/TS, FM-IN, ADC, CVBS, VGA, SPDIF-OUT, R-TP,|HDMI support|1|
|Cubieboard 2|ARM® Cortex™-A7|5V/2A|1 GB|480MHz|Wifi, BT, ethernet, USB|I2C, SPI, RGB/LVDS, CSI/TS, FM-IN, ADC, CVBS, VGA, SPDIF-OUT, R-TP,|HDMI support|2|
|Cubieboard 3|ARM® Cortex™-A7|5V/2.5A|1 GB|480MHz|Wifi+BT, ethernet, on board antenna|I2S, I2C, SPI, CVBS, LRADC x2,UART, PS2, PWM x2, TS/CSI, IRDA, LINE and FMIN, TVIN x4|HDMI, VGA|2|
|Cubieboard4 CC-A80|ARM Cortex-A15x4|5V/4A|1 GB|1.3 GHz|WiFi, ethernet, Bluetooth,4 USB|UART x3 ,I2C x3 ,JTAG|HDMI andVGA support|8|
|Radxa rock Pro RK3118|ARM Cortex-A9|5v|2GB|1.6Ghz|WiFi, ethernet, Bluetooth,|GPIO, I2C, SPI, ISR.|HDMI|4|
|Banana Pi  M2|ARM Cortex-A7|5V|1 GB|1 GHz|WiFi, ethernet,4 USB|GPIO,UART,I2C BUS,SPI BUS|HDMI, LVDS/RGB|4|
|Banana Pi M3|ARM Cortex-A7|5V/2A|2GB|1.8 GHz|WiFi, ethernet, Bluetooth|GPIO, UART, I2C bus, I2S bus, SPI bus, PWN|HDMI, MIPI Display Serial Interface|8|
|Orange pi plus 2|Cortex-A7|5V|2GB|600 Mhz|WiFi, ethernet,|UART|HDMI,CVBS|4|
|Orange pi PC plus|ARM SoC (ARMv7)|5v|1GB|600 Mhz|WiFi,ethernet|UART|HDMI,CVBS|2|



As per the target specifications, from the above list of processors, Raspberry pi 3 Model B is selected since it has provision for both Wi-Fi and bluetooth communication. Comparatively, it has less power consumption.


<div class="page-break"></div>

**Raspberry pi 3 Model B**

***Model specifications***

|Parameters|Value|
|----------|-----|
|CPU|ARMv8 BCM2837 64bit Quad-Core Processor|
|Processor Speed|1.2GHz|
|WiFi|On-Board|
|On-Board Bluetooth|Bluetooth Low Energy|
|RAM|1GB|

***Technical specifications***

|Parameters|value|
|----------|-----|
|USB ports|4|
|Ethernet|Onboard 10/100 Ethernet RJ45 jack|
|Dimensions|85mm x 56mm(Roughly 3 1/2" x 2 1/4")|
|GPU|Dual Core VideoCore IV® Multimedia Co-Processor|
|Power|5V 2.4A via Micro USB|
|Video input|CSI camera port|
|GPIO pins|40|
|SD card|Micro SD|
|Audio/Display Output|Audio :3.5mm L+R,HDMI Video: HDMI,DSI Display PortComponent over 3.5mm|
|Power Consumption|200mA|


<div class="page-break"></div>

***ARDUINO Mega***

|Parameters|Value|
|----------|-----|
|Input Voltage|7-12 V|
|Operating Voltage|5 V|
|Flash memory|128 KB of which 4 KB used by bootloader|
|SRAM|8 KB|
|EEPROM|4 KB|
|Digital I/O|54 Digital Pin|
|Programming software|Arduino|
|DC Current per I/O Pin|40 mA|


***Battery***

* Li-Po Battery

|Parameters|Value|
|----------|-----|
|Capacity|2200 mAh|
|Constant Discharge|20 C|
|Peak Discharge (10 sec)|30 C|




***BATTERY CHARGER***

* Dynam Supermate DC6 DC Multi Function Balance Charger/Discharger

|Parameters|Value|
|----------|-----|
|Charge rate|0.1 A - 5.0 A|
|Discharge rate|0.1 A - 1.0 A|
|Charge/Discharge cycle|1 - 5 times|


<div class="page-break"></div>

***IMU Sensor***

* GY-85  Sensor Modules 9 Axis Sensor Module

|Parameters|Value|
|----------|-----|
|Chip|ITG3205 + ADXL345 + HMC5883L|
|Power Supply|3-5 v|
|Communication|IIC|


***Motor***

* 24 V BRUSHLESS DC MOTOR

|Parameters|Value|
|----------|-----|
|Rated voltage|24|
|Rated Speed|1000 RPM|
|Rated Torque|16.05 Kg-Cm|
|Peak Torque|40.10 Kg-Cm|
|Peak Current|24.3 A|
|Weight|2 Kg|
|Length|140 mm|

***Motor Driver***

* DUAL DC MOTOR DRIVER 20 A

|Parameters|Value|
|----------|-----|
|Voltage|6 V-18 V|
|Current|20 A|
|Maximum Peak Current|50 A|
|number of motors|2|


<div class="page-break"></div>

***Sensor***

* Laser range finder GLM 100C

|Parameters|Value|
|----------|-----|
|Measuring Range|0.05-100 m|
|Accuracy| ± 1.5 mm|
|Rated voltage|3.7 V|
|Capacity|1.25 Ah|
|Measurement per battery charge|25,000|
|Weight|approx 0.14 Kg|
|Dimensions|51 x 111 x 30 mm|
|Data transfer|Measures|
|Bluetooth®|Bluetooth® 4.0|
|Micro USB cable|USB 2.0|
|Charging voltage|5.0 V|
|Charging current|500 mA|
|Dust and splash protection|IP54|

***Bluethooth Tag***

|Parameters|Value|
|----------|-----|
|Weight|9 g|
|Dimensions|5.2 x 1.1 x 3.1 cm|
|Battery|Lithium_cr2032|
|life|6 Month|
