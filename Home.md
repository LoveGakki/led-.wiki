Welcome to the led- wiki
1. project objective and what you expect to see?
 To use Raspberry Pi to control the Led turning on or off.
2. components needs 
 Firstly, a Raspberry Pi mainboard, a T-cobbler, 40-pin GPIO header, a led light, a resistance，breadboard and two 1-pin cables. console cable. Software: Mac os X and  Raspbian image file installed in the SD card. SD card image writer.(http://www.tweaking4all.com/software/macosx-software/macosx-apple-pi-baker/)
3. Setup procedure
 a. link the Raspberry Pi mainboard and the breadboard via the 40-pin GPIO header.
 b. one 1-pin cable in GPIO 4(PIN 7) to the positive of led, the negative of led is to the positive of the resistance, then, the negative of the resistance to the GND(pin 9)
 c. use the console cable(black one to GND; white one to TXD; green one to RXD) and the usb plug in to the mac. 
 d. use the sd card plug in the slot. then power it up.
 e. write the username and password.
 f. use the build-in GPIO code document
    1) get the root of the system
     write 'sudo python'
     and write 'import PRI.GPIO as the GPIO'.
    2) setup the pin number 
     write'GPIO.setmode(GPIO.BCM)'
       then turn the this on
     write'GPIO.setup(7, GPIO.OUT)
    3) turn on the led
     write'GPIO.output(7, GPIO.HIGH)'
       turn off the led
     write'GPIO.output(7, GPIO.LOW)'
    4) exit the python command
     write 'exit()'
4. Summary and FAQS
  Generally speaking, the important things of how to make a led circuit are in the GPIO use and how to use the software.and use the terminal to control the led.
  FAQS:      1. how to make the led flicker?
        Answer: firstly build a 'flicker.py' then write 'sudo flicker.py'
               the content of 'flicker.py'
"import RPi.GPIO as GPIO
import time
GPIO.setmode(GPIO.BOARD)
GPIO.setup(7, GPIO.OUT)
while True:
    GPIO.output(7, True)
    time.sleep(1)
    GPIO.output(7, False)
    time.sleep(1)" [this code was quoted from the Github user ether0x2ca and there is the link:https://github.com/ether0x2ca/led_test/blob/master/led_test.py]
       