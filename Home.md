# Optical Fingerprint Scanner
While there are many types of fingerprint sensor out there, ranging from capacitive sensor like TouchID that came out with the iPhone 5S to ultrasonic sensor used in the Samsung Galaxy S10 series, optical fingerprint sensor remains the most economic option for electronic hobbyists. One of the most popular optical fingerprint sensor is the one from [Adafruit](https://www.adafruit.com/product/751). This is due to their useful library and tutorials that enable beginners to implement the sensor with their prototyping boards in a few easy steps. There are, however, alternative [options](https://www.amazon.com/FlashTree-Optical-Fingerprint-Arduino-Mega2560/dp/B07GD7Z4T7) out there that will work similarly and able to use the library Adafruit provides for more budget consumers.

# How does it work?
The scanner starts scanning your fingerprint when you placed your finger on the glass plate. An LED illuminate the ridges of your finger and a camera sensor similar to most modern sensors used in digital cameras and smartphones captures your fingerprint. The image is then inverted, with darker areas representing more reflected light (the ridges of your fingers) and lighter areas representing less reflected light (the valley between the ridges). The on-board processor then checks if the image is clear and retake the image with an adjusted settings if the image is rejected.
Once the image is accepted, the on-board processor then processes image using highly complicated algorithms to recognize and analyze specific features of the fingerprint. The fingerprints can then be stored in the on-board memory and can be used for comparison when needed.
For a more detailed explanation on how a fingerprint scanners work, visit [HowStuffWorks.Com](https://computer.howstuffworks.com/fingerprint-scanner2.htm)!

# What's the specification?
While specifications vary from device to device, they all fall within a range of what is considered acceptable. Here's the specification from a FlashTree fingerprint scanner.

Supply voltage: DC 3.8 to 7.0V  
Backlight color: red  
Operating current: <60mA  
Peak current: <85mA  
Fingerprint image input time: <0.5 seconds  
Window area: 15 × 17mm  
Matching method: Comparison method (1: 1)  
Search method (1: N)  
Characteristic file: 384 bytes  
Template file: 786 bytes  
Storage capacity: 100  
False Acceptance Rate (FAR): <0.001% (default)  
Refusal rate (FRR): <1.0% (default)  
Search time: <500 ms (1: 100 average)  
Host interface: UART (TTL logic level)  
Communication baud rate (UART): 57600(default)  
Size:44.3*20.2*17mm  

And here's the specification for the Adafruit fingerprint scanner.

Supply voltage: 3.6 - 6.0VDC  
Operating current: 120mA max  
Peak current: 150mA max  
Fingerprint imaging time: <1.0 seconds  
Window area: 14mm x 18mm  
Signature file: 256 bytes  
Template file: 512 bytes  
Storage capacity: 162 templates  
Safety ratings (1-5 low to high safety)  
False Acceptance Rate: <0.001% (Security level 3)  
False Reject Rate: <1.0% (Security level 3)  
Interface: TTL Serial  
Baud rate: 9600, 19200, 28800, 38400, 57600 (default is 57600)  
Working temperature rating: -20C to +50C  
Working humidy: 40%-85% RH  
Full Dimensions: 56 x 20 x 21.5mm  
Exposed Dimensions (when placed in box): 21mm x 21mm x 21mm triangular  
Weight: 20 grams  

# How to use it?
The fingerprint scanner has 
For a more detailed tutorial, visit [Adafruit.](https://learn.adafruit.com/adafruit-optical-fingerprint-sensor/wiring-for-use-with-arduino)

# An Example:


# Resources:
https://computer.howstuffworks.com/fingerprint-scanner2.htm  
https://learn.adafruit.com/adafruit-optical-fingerprint-sensor/overview