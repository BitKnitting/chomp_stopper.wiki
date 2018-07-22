I ordered [PIR motion detectors from Amazon](https://amzn.to/2yCxeAd).  
<p align="center"><img src="https://i1.wp.com/henrysbench.capnfatz.com/wp-content/uploads/2016/02/HC-SR501.jpg" alt="HC-SR501 motion sensor"></p>   
   
 [Henry's Bench had a great write up of this HC-SR501 motion sensor](http://henrysbench.capnfatz.com/henrys-bench/arduino-sensors-and-input/arduino-hc-sr501-motion-sensor-tutorial/).
# Keep in Mind
### Initialization Time
Henry's Bench notes: *The device requires nearly a minute to initialize.  During this period,  it can and often will output false detection signals.  Circuit or controller logic needs to take this initialization period into consideration.*  
### Setup
I set up the PIR sensor for the 3 second time delay and range of ~7 meters.  Henry's image shows how the PIR sensor will work:
<p align="center"><img src="https://i2.wp.com/henrysbench.capnfatz.com/wp-content/uploads/2016/02/HC-SR501-Dance-Floor-3-Sec-Single.png?resize=1024%2C291" alt="text" width=700></p> 
This PIR sensor is different than another I use for my ["we've got mail"](https://bitknitting.wordpress.com/2017/08/02/weve-got-mail/) project.  Make sure to see Henry's write up...for setting the knobs but also to understand the time delay between motion detection.
# Test Wiring
<p align="center" ><img src="https://github.com/BitKnitting/stop_chomping/blob/master/images/PIR-itsybitsy-wiring.png" alt="test wiring" width=400></p>  

# Test Code
CircuitPython code I used to test:
```
import board
import digitalio
import time

LED_PIN = board.D13  # Pin number for the board's built in LED.
PIR_PIN = board.D12   # Pin number connected to PIR sensor output wire.

# Setup digital input for PIR sensor:
pir = digitalio.DigitalInOut(PIR_PIN)
pir.direction = digitalio.Direction.INPUT


# Setup digital output for LED:
led = digitalio.DigitalInOut(LED_PIN)
led.direction = digitalio.Direction.OUTPUT
led.value = False
while True:
    pir_value = pir.value
    print(pir_value)
    led.value = pir_value
    time.sleep(1)
```
Note: I put in the sleep time of 1 second because I ran this within mu.  The serial port is too slow to work unless a sleep delay is stuck in the loop.

