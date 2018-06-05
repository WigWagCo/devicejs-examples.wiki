RP200 setup consists of the following steps:
1. BACnet interfacing
2. MODBUS interfacing
3. Network connection
4. Provide Power
5. Complete setup

In this example, we will setup an IMOD6 as a `MODBUS` device and thermostat as a `BACnet` device

## BACnet interfacing
The thermostat is a device capable of supporting other devices using the BACnet protocol. *Note* BACnet devices are always connected to lower RS485 ports of the RP200. See the image below.
<p align="middle">
<img src="https://github.com/WigWagCo/devicejs-examples/blob/master/RP200-screenshot/bacnet.JPG" alt="alt text" width="500" height="350">
</p>

## MODBUS interfacing
IMOD6 is a simple I/O device supporting the use modbus protocol controlled devices. Modbus is always connected to the upper RS485 port of the RP200. See the image below. 
<p align="middle">
<img src="https://github.com/WigWagCo/devicejs-examples/blob/master/RP200-screenshot/modbus.JPG" alt="alt text" width="500" height="350">
</p> 

## Connect to a network via ethernet 
Connect an ethernet cable to the RP200 *Must be the right side port*
<p align="middle">
<img src="https://github.com/WigWagCo/devicejs-examples/blob/master/RP200-screenshot/ethernet.JPG" alt="alt text" width="500" height="350">
</p>

## Insert power
Provide power to the RP200.  
<p align="middle">
<img src="https://github.com/WigWagCo/devicejs-examples/blob/master/RP200-screenshot/power.JPG" alt="alt text" width="500" height="350">
</p>

## COMPLETE
The RP200 is fully booted when the LED status light remains solid blue. The RP200 is now ready to be configured. 
<p align="middle">
<img src="https://github.com/WigWagCo/devicejs-examples/blob/master/RP200-screenshot/fullSetup.JPG" alt="alt text" width="500" height="350">
</p>

