
### Start Configuration Tool
Change to the config tool directory

    cd RR-duino/jmri-RR-duino
    python3 ./pico-rr-duino-setup.py

### Configure node address

<b>Before anything else make sure pin 2 is grounded on your node.</b>

Set the following:
  - Set port to /dev/ttyUSB0 (or whatever shows in the previous step)
  - Set port speed to 38400
  - Tab to Connect button and press Enter.
  - Tab to Address field, enter unique number for this node.
  - Tab to 'Set address' button and press Enter
  - Tab to 'Store to EEPROM' and press Enter
  
![](https://raw.githubusercontent.com/manu-fwi/RR-duino/master/pictures/pico_rr_duino_set_address.png)

The address is now stored, you can disconnect and unground pin 2.

As a side note: if you have several nodes connected (eg if they are on a rs485 bus), make sure you only set one address at a time (only one node can have its pin 2 grounded at a time) to avoid any confusion.

