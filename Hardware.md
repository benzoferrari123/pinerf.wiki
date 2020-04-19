Trigger pulled and no face detected -> Do not fire# Structure

In this project, two separate Raspberry Pis are used with two separate functions: a Pi Zero located internally within the Nerf gun and a Raspberry Pi located at the turret base. 

The Pi Zero is responsible for handling the scripts associated with the operation of the gun itself. The turret base is responsible for performing the facial recognition algorithms, alongside any digital signal processing required. 

The Pi Zero will run Python and the main Pi will run C++ software.
# Security Information

When configuring both of the Pis, security is an important aspect especially in the context of guns. Given the emphasis on security, the following steps must be taken to help prevent unauthorised access:

- Configure both of the Pis to be connected onto a hidden, secured, wifi network
- Change the default password of the raspberry pi user
- Use local accounts rather than default root accounts
- Configure SSH to only allow certain users to access SSH (and disable root login)
- Enable SSH keys to prevent sending raw passwords over the network
- Enable a firewall to manage open communication ports
- Disable unneccessary programs
- Use SCP rather than FTP for file transfer
