# Proof of Life

## Is everything powered on?

Check the below lights and power indicators to see if everything is working. If anything is missing, double check all power:
* Red Power light for each surge protector (4 total)
* Blue light on power brick in each keypad enclosure (4 total)
* Mosfetti orange power indicator
* Green light on adafruit touch sensor board
* all 4 tvs on and showing an image

## Are boards communicating?

* Pressing any key on the keypad should produce a sound
* Touching a screw post on back of keypad should also make a sound
* When any indicator lights (red blue green) (ABC)
* When unlocked light flashes briefly (D)

# Troubleshooting

If any of the tests fail, check the following:

## One key on the keypad isn’t working!

During transit, connections may have loosened. 
* Use operator manual to make sure keys are being pressed properly
* Check to see that the bolt of the broken key is tight and the wire has good connection.
* Connection may have also come loose on the screw terminals on the board. These can be retightened as well.
* Terminal block is plugged into board


## no keys are responsive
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

## A severe electrical impact went through the sensor and shorted a board!

While this is very unlikely, extremely high energy traveling though the sensors can short a board. Try other troubleshooting first before assuming a board is damaged as they have built in safety mechanisms for excess voltage.


## When I press the keypad, nothing happens!

The sensitivity has been tuned so that it responds to most people’s touch. However, different electrical environments can change it’s effectiveness. If the buttons are not activating or are activating too much, then the sensitivity can be adjusted.