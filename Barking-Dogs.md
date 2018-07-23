When the chomp stopper detects movement, it sends the dogs.
<p align="center"><img src="https://github.com/BitKnitting/stop_chomping/blob/master/images/small_barking_dogs.jpg" alt="small dogs barking" width=400></p>
Well...not actually. Once movement is detected - say from THIS furry friend:
<p align="center"><img src="https://github.com/BitKnitting/stop_chomping/blob/master/images/rabbit-in-yard.jpg" alt="rabbit fence"></p>   
  
# Initial Test
I hope to use Adafruit's Itsy Bitsy m0 Express running CircuitPython.  But how well can I get it to make a dog barking sound?  It turns out to be easy.
## Test Hardware Setup
* [Adafruit Mono 2.5W Class D Audio Amplifier - PAM8302](https://www.adafruit.com/product/2130)
* [3 Watt 8 Ohm Mono Speaker](https://amzn.to/2A1h6ZN)


I don't have the amplifier/speaker I'm going to use.  Instead, I'll test with a pair of headphones using the technique [discussed in one of Adafruit's Learning Guides](https://learn.adafruit.com/adafruit-circuit-playground-express/circuitpython-audio-out):
<p align="center"><img src="https://cdn-learn.adafruit.com/assets/assets/000/047/228/small360/circuit_playground_hp.png" alt="audio setup with headphone"></p>     

Instead of a Circuit Playground Express, I used an Itsy Bitsy m0 Express

## The Sound of a Dog Barking
I want my sound to playback using CircuitPython software.  In order to do this, I needed a fairly small PCM 16-bit Mono WAV file sampled at 22KHz. I found [this WAV file of a dog barking](http://www.wavsource.com/snds_2018-06-03_5106726768923853/animals/dog_ruff.wav).  I converted the file into the [dog_ruff_16bit.wav file](https://github.com/BitKnitting/stop_chomping/tree/master/audio).  Following [the instructions for converting sound files in Audacity by Adafruit/Mike Barela](https://learn.adafruit.com/microcontroller-compatible-audio-file-conversion).
## Circuit Python code
I used mu to "save" this code.py file:
```
# Bark on the Itsy Bitsy

import board
import gc
import audioio


gc.collect()   # make some rooooom

def bark():
    print("")
    print("----------------------------------")
    print("bark")
    f = open("dog_ruff_16bit.wav", "rb")
    a = audioio.AudioOut(board.A0, f)
    a.play()
    while a.playing:
        pass
    print("finished")

######################### MAIN LOOP ##############################
while True:
  bark()   
```
Worked great!  
# Prototype Test
On to the prototype!  The components I am using are what were used for [the Circuit Playground Sound Box tutorial](https://learn.adafruit.com/circuitpython-sound-box/overview)  
## Hardware
Besides the Itsy Bitsy m0 Express, I am using:
* a [3 Watt 8 Ohm mono speaker](https://amzn.to/2MZmz5H)
* [Adafruit's mono amplifier](https://amzn.to/2KdTkOZ)
* A potentiometer I had to control the volume.  The barking was surprisingly loud and annoying!

