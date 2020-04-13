# Overview
This part of the project is handling the software control of the Raspberry Pi Zero. This Raspberry Pi is embedded within the Nerf blaster itself. This specific version of the Raspberry Pi was chosen for several reasons. Firstly, the Pi Zero is physically **small** in size. This allows it to better fit within the internal dimensions of the gun. A full size Pi will not fit within the limited size of the gun. Additionally, the Pi Zero is minimalist. Ideally, the Pi will be powered from the internal batteries of the gun. This will allow the gun to be more usable as it only requires the batteries to be charged, instead of requiring two separate charging methods. This also means that the gun will remain active for longer.

As a physical cable between the gun and turret base is not desired, it is appropriate to have both of the Pis connected to the same wireless network. Due to the additional resources required for a wireless network to be ran, the host of this network is the turret base. This also allows the potential for several Nerf guns to be connected to the same turret base. 

The programming language used for the Nerf gun scripts is Python. There are several justifications for this. As the Pi Zero must use as little battery power as reasonably possible, it is best if any digital signal processing or facial recognition should be ran on the turret base Pi. The Pi Zero should ideally have minimal processing requirements to conserve power. Therefore, the Pi is responsible only for capturing the camera signal data and transmitting it back to the turret base. The Pi will then receive some sort of signal from the turret base, signalling that the facial recognition algorithm has returned either a positive or negative result. Additionally, the libraries available that are used to access the Pi Zero camera are widely available in Python and are not well supported yet within C++. Using Python allows easier interaction between the software and IO of the Pi.

# Operation
As previously mentioned, this script must handle two purpose: sending the camera data to the turret base pi and receiving a data signal from the turret base pi which will operate a transistor circuit. This script connects the the main turret base Pi through the use of Sockets. One socket is used for both receiving and sending data along different ports. The turret base will act as the server which provides this socket. 

The script starts by attempting to connect to this socket. A continuous loop is created that forces the script to continually attempt to connect to this socket. This means that the client cannot physically start any recording of the camera data until a connection with the server is established.

Once a connection with the server is established, the script starts recording the data from the camera. The camera is given two seconds to prime and the script begins recording the camera data. The script will continually record the data received from the camera and will transmit it over the socket to the turret base. Every time the script does this, it checks the incoming data received from the turret. If the turret send a '1' signal, the Pi will enable one of its I/O pins and will switch a transistor circuit. Otherwise, the turret base will send a '0' signal and the Pi will turn off the I/O pin, disabling the transistor. A buffer for receiving the data is set in the constants at the top of the file. Although the buffer in this script is particularly high and could be reduced, it was kept at this level as it allows the script to be updated in the future to accept more 'complicated' signals from the turret base, theoretically increasing its functionality.

The Pi uses two of its I/O pins in this script. One pin is used as a reset fallback. If the Pi Zero was to crash or not successfully connect to the configured WiFi for any reason, this signal can be used to force reboot the Pi. This signal is send along a Pin specified in the constants at the top of the file. This script checks for the falling signal received from the input and the pin is configured as an input port in pull up mode. This script will run the system command "sudo shutdown -r now", forcing the Pi to immediately reboot.

The Pi also uses an output port which will be used to operate the transistor. This port is also defined in the constants at the top of the file. When the Pi receives a signal from the turret base, it uses that signal to operate this output port. 

# Testing Scripts
To confirm the operation of this script, a purely software test has been uploaded. This verifies the operation of the sockets within the program. This script removes all Pi related code to allow it to be ran using a host PC. This script uses the webcam of the host PC instead of the Pi camera for testing the transmission of camera data along the sockets. 

A server is included within these files that can also be ran on the same host PC. This server will handle the receiving of the camera data alongside sending a 'dummy' signal representing the data that will be received by the Pi Zero.

The script uses the "CV2" library to handle the web camera data. The local IP of the host machine is used to connect the two scripts, although in theory, the scripts could be ran on different machines and have their IP addresses updated in each script where appropriate. 

# Acknowldgements
Some code has been reused and referenced in the creation of this script. Full credit to all of the authors listed below:
* [PiCamera Official Documentation](https://picamera.readthedocs.io/en/release-1.9/recipes1.html#capturing-to-a-network-stream)
* [Github Gist: Kittinan](https://gist.github.com/kittinan/e7ecefddda5616eab2765fdb2affed1b)
