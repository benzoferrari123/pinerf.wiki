# Voltage Regulator

The voltage provided by the D-batteries is about 6.4V and the Raspberry Pi Zero operates at 5V. Because the battery voltage will decrease with time, it was necessary to get a voltage regulator with a low dropout voltage. The LDO voltage regulator we used had a dropout voltage of 300mV at 500mA, providing more than enough operation room.

# Trigger Solution

To ensure the gun could only fire when the correct face is detected and the trigger is pulled, the Pi Zero sends a high signal when the face is detected to either the base of a PNP BJT or to a relay. The PNP BJT solution can be seen in the electronic design PDF and the relay solution can be seen in the MultiSim schematic. Only the BJT solution was proved to work in the physical system as lab access was lost shortly after the relay arrived.