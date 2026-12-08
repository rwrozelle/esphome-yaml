# Power Management Testing of esp32-c6 DFRobot Fire Beetle
Testing the external power_management component using the Nordic Semiconductor Power Profiler Kit II (PPK2)

## 2026-Dec-08

### Test Scenario - Suspend Main Loop, Light Sleep, OpenThread,  300s Poll Period, Coap Server 300s Ping Interval

* Test Date 2026-12-08
* EspHome Dev, using esp-idf 6.1.0
* DUT: ESP32-C6FH4 (QFN32) (revision v0.2) (esp32-c6 DFRobot Fire Beetle v1.2
* DUT Features: Wi-Fi 6, BT 5 (LE), IEEE802.15.4, Single Core + LP Core, 160MHz, Crystal frequency: 40MHz
* Power Supply: 3.3V pin
* OpenThread Sleepy End Device with 300 second Poll Period
* Automatic Light Sleep enabled
* Uptime Sensor on a 300 second Interval.
* Main Loop Suspended.
* External Component Coap_Server on 300 second Ping Interval, Integrated to HA using Coap_Client_For_Esphome

### Test Results
* 24 µA - Reading when no MCU attached to PPK2 power leads
* 66 µA - Baseline Light Sleep
* 80 µA - 1 Hour Average post startup

![Alt text](./test-espc6-ot-pm-coap.png)

