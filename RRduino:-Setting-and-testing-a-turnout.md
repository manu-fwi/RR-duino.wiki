Same process as for setting a sensor to begin with up to this: choose the Turnouts setup button:

![turnout setup button](https://github.com/manu-fwi/RR-duino/blob/master/pictures/turnoutSetup.png)

Then you are presented with a window:

![turnout setup screen](https://github.com/manu-fwi/RR-duino/blob/master/pictures/pico_rr_duino_turnout_screen.png)

There you can set the subaddress of the turnout (a number between 1 and 62 that identifies uniquely a turnout on the node) the pin number for the servo to move the turnout, the angles corresponding to closed and thrown positions (this can be fine tuned see below). You can setup pins to control a relay when the servo moves to a position: Relay pin 1 is activated when the servo moves to closed position and pin 2 when moving to thrown position. These pins can be pulsed also (check the box).
When you are satisfied press "commit turnout" and it will appear in the list on the right side.

To fine tune the angles to position the turnout, select the turnout in the list and press the buttons below the list to set the position and correct the values from what you find is best for your turnout.

# Testing a turnout

Click on the test setup button in the main menu:

![Test setup button](https://github.com/manu-fwi/RR-duino/blob/master/pictures/testSetup.png)

The next window lets you do the testing:[TODO]