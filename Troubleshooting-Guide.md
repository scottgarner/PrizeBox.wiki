# Proof of Life

## Is everything powered on?

Check the below lights and power indicators to see if everything is working. If anything is missing, double check all power:
* Red power light on each surge protector
* Blue power light on power cable brick in each keypad enclosure 
* Orange power light on Mosfetti board
* Green power light on Adafruit touch sensor board
* TV is on and showing an image

Each wall has its own set of these, for 4 total.

## Are boards communicating?

* Pressing any key on the keypad should produce a sound
* Touching a screw post on back of keypad should also make a sound
* When any indicator lights (Red, Blue, and Green) a corresponding light should show on the Mosfetti board (A, B, or C)
* When the door is unlocked, a light on the Mosfetti board light flashes briefly (D)

# Troubleshooting

If any of the tests fail, check the following:

## One key on the keypad isn’t working!

During transit, connections may have loosened. 
1. Use operator manual to make sure keys are being pressed properly.
2. Check to see that the bolt of the broken key is tight and the wire has good connection.
3. Connection may have also come loose on the screw terminals on the CodeTV PCB. These can be retightened as well with a small screwdriver.
4. Screw terminal block is plugged into board.


## No keys are responsive

* power light is on adafruit
* USB connection from computer to pico2
* verify that software is communicating
* replace adafruit with spare part

## Exterior lights are not responding (mosfetti)

* Double check orange light is on
* ABC light up but colors don’t, check screw terminal connections on mosfetti
* If there is power but no lights, check screw terminals between mosfetti and pcb
* replace mosfetti with spare part

## Lock is not responding (mosfetti)

* Double check orange light is on
* D light up but lock doesn’t release, check screw terminal connections on mosfetti
* If there is power but no D light, check screw terminals between mosfetti and pcb
* replace mosfetti with spare part

## Nothing is working!

* If all connections are correct, it is possible that the Raspberry Pi Pico 2 has failed. Replace with a space after updating its software with the [Arduino IDE](https://github.com/scottgarner/PrizeBox/wiki/Arduino-IDE-Setup).

## Keys are still unresponsive or trigger on their own.

Key sensitivity has been tuned to respond to most people’s touch. However, different electrical environments can change responsiveness. If all else fails, the key press/release threshold can be manually adjusted in [Prize.ino](https://github.com/scottgarner/PrizeBox/blob/8873aa878c8f7feb369fb95011b0b56e146a1ca8/Arduino/PrizeBox/PrizeBox.ino#L88-L89).

* `touch_threshold`: This value determines how much the capacitance of the sensor needs to change to be considered a touch. A lower touch threshold makes the sensor more sensitive to touches, but also more likely to register noise as a touch. 
* `release_threshold`: This value determines how much the capacitance needs to change from its initial baseline after a touch to be considered a release. A lower release threshold makes the sensor more sensitive to releases, but also more likely to register noise as a release. 

After changing these values, each Pico 2 must be reprogramed with the [Arduino IDE](https://github.com/scottgarner/PrizeBox/wiki/Arduino-IDE-Setup).
