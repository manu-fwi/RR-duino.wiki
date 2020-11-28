#### What is it for?

This script can be run on any computer, it is a small server to which JMRI connects (via the JMRI_RR_duino.py jython script) and any RR_duino busses through a controller node (ESP8266 running the RR_duino_controller sketch). It will route the JMRI orders to the correct bus through the ESP8266, and also the other way around, it will report all state changes from the nodes on the different busses.

#### Config file: 

jmri_to_rr_duino_busses.cfg: this is a JSON formatted object, as below

    {
    "busses_config":{"1":false,"3":true},
    "nodes_addresses":{"1":[1,2,3,4,5,6,7,8,9,10]}
    }

"busses_config" option: a dictionnary of busses numbers and auto-discover option; that is {"1":false,"3":true} means that bus number 1 has auto-discover disabled and bus number 3 has it enabled.

"nodes_addresses" option: a dictionnary of busses numbers and a list of expected nodes addresses; that is {"1":[1,2,8,12,45]} means that nodes with addresses 1,2,8,12 and 45 must be looked up in priority for bus number 1. Other addresses will be tried unless auto-discovery is disabled (see above).

An empty config file `{}` is OK. Busses should report their presence and auto-discovery will be assumed so nodes on the busses will be found.
These options are there if you want to speed up the process by designing addresses to look up in priority using "nodes_addresses" options and if you want to disable auto-discovery.

There are more options but the defaults should be good for normal use.

#### Run the script from a terminal: `python3 jmri_to_rr_duino_busses.py`

You should get this line in the console:

RR_duino_monitor listening on  192.168.0.22  at ports  50010 and 50011

This tells you the IP address of the computer and the ports (these are the default ones) it will use. This must match what is in the jython script (JMRI_RR_duino.py) and the ESP8266 sketch (RR_duino_bus_controller).