RP200 setup have following step by step process.
1. BACNET interfacing
2. MODBUS interfacing
3. Insert ethernet
4. Insert power
5. Complete setup

here we will setup `IMOD6` as a `MODBUS` device and `THERMOSTAT` as a `BACNET` device

## BACNET interfacing
Thermostat is a device which support bacnet device. bacnet is always connected to lower one port of RS485 to RP200. you can see this is the image.
<p align="middle">
<img src="https://github.com/WigWagCo/devicejs-examples/blob/master/RP200-screenshot/bacnet.JPG" alt="alt text" width="500" height="350">
</p>

## MODBUS interfacing
IMOD6 is a device which support modbus protocol. modbus always connected upper one port of the RS485 to RP200. check it in the following image.
<p align="middle">
<img src="https://github.com/WigWagCo/devicejs-examples/blob/master/RP200-screenshot/modbus.JPG" alt="alt text" width="500" height="350">
</p> 

## Insert ethernet 
Now provide a good internet connection to the RP200 using Ethernet.
<p align="middle">
<img src="https://github.com/WigWagCo/devicejs-examples/blob/master/RP200-screenshot/ethernet.JPG" alt="alt text" width="500" height="350">
</p>

## Insert power
Provide power to the RP200 to the power input. then it will start to program.  
<p align="middle">
<img src="https://github.com/WigWagCo/devicejs-examples/blob/master/RP200-screenshot/power.JPG" alt="alt text" width="500" height="350">
</p>

## COMPLETE
wait for the led to be solid blue 
<p align="middle">
<img src="https://github.com/WigWagCo/devicejs-examples/blob/master/RP200-screenshot/fullSetup.JPG" alt="alt text" width="500" height="350">
</p>

## Test that I can edit and push from remote repo ##
