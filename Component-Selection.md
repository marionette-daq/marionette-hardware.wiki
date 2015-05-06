There is an ongoing theme with all components selected for Marionette.  We wanted the cheepest, bestest, and most available components.  For  the most part we were able to achieve these goals.  Below is a description of the components selected for use.

## ESD8008
These TVS diodes provide the needed ESD protection for Marionette.  We selected this diode for a few reasons:
* Small package size
* Simple flow-through style which allows easier PCB layout
* 8 diodes per package, this reduces the number of components needed to be hand placed YAY!

## LM3671 - 3.3V SPS
This device serves as our 3.3V digital power supply. This device is small, only needs 3 external components (2 caps and an inductor) and easily provides enough current for Marionettes operation.  Its cheep (~$1.00), and available from both Digikey and Mouser.

## TC1262 - 3.3V LDO
This device serves as our 3.3V analog power supply. It has ultra low noise operation and low drop out voltage. Its cheep (~$0.60), and available from both Digikey and Mouser. The down side to this package is, it is large.  Currently we have lots of available space on v1 but for future versions we might want to revisit this component and find a smaller package. 

## LK112 - 1.8V LDO
This device serves as our 1.8V supply to the USB ULPI PHY. Its small, relatively cheep (~$0.80) and both Digikey and Mouser have it on hand.

## USB3320 - ULPI PHY
The use of this device allows us to use the same USB connector for USB-HS and USB-FS operation.  We can utilize the carkit mode of the chip.  This switches the USB_P and USB_M outputs from the ULPI interface, and pipes them out the audio left and right ports. This functionality will be primarily utilized for DFU for marionette, where we can program marionette through USB instead of SWD. This device is available from both Mouser and Digikey and isnt horribly expensive (~$1.80).

## MAX3051ESA - CAN Transceiver
3.3V 1Msps CAN Transceiver. It provides a slope-control mode which can be used to program the slew rate of the transmitter for data rates of up to 500kbps. This reduces the effects of EMI which allows the use of unshielded twisted or parallel cable.  


