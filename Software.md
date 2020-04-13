# Structure

In this project, two separate Raspberry Pis are used with two separate functions: a Pi Zero located internally within the Nerf gun and a Raspberry Pi located at the turret base. 

The Pi Zero is responsible for handling the scripts associated with the operation of the gun itself. The turret base is responsible for performing the facial recognition algorithms, alongside any digital signal processing required. 

The Pi Zero will run Python and the main Pi will run C++ software.