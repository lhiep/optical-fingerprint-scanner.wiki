# How to use it?
## Connection
### 4-Wire Module
Depending on the fingerprint scanner, it may have 4 or 5 wires. The scanner from Adafruit has 4 wires: A ground, a VCC, a TX, and a RX. The GND will be connected to ground, the VCC will be connected to 5V, TX and RX will be connected to any digital pins on the Arduino as they can be configured within the code. An example can be seen below.
![arduino connection](https://cdn-learn.adafruit.com/assets/assets/000/002/500/medium800/biometric_passthru.jpeg?1396783829)

### 5-Wire Module
An additional 3.3V wire may be required on certain model of the fingerprint scanner. An example can be seen below.
![arduino connection 2](https://github.com/lhiep/optical-fingerprint-scanner/blob/master/Images/image.png?raw=true)

### Wire Color Code
Blue (Touch VCC): This is should be connected to the 3.3V  
Yellow (Touch Data): This pin will provide a high signal when a finger is touching the glass.  
Red (VCC): This pin can accept 3.8V to 7V DC and provides the power for the module.  
Green (TX): Output pin, must be connected to the RX on the Arduino.  
White (RX): Input pin, must be connected to the TX on the Arduino.  
Black (GND): Ground pin

## Fingerprint Enrollment
There are two ways to enroll a fingerprint. One way is directly through the Arduino code library. The second way is to use the [SFGDemo software](https://github.com/lhiep/optical-fingerprint-scanner/tree/master/SFGDemoV2.0).

For a more detailed tutorial, visit [Adafruit.](https://learn.adafruit.com/adafruit-optical-fingerprint-sensor/wiring-for-use-with-arduino)