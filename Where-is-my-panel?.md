# My panel isn't shown in DCSFP!

Possible reasons :
* panel is broken
* you are not using a powered USB hub
* manufacturer has released new panel model having new Product ID (PID)
* panel is not supported (see homepage for supported panels)

## Troubleshooting

Go to Windows Device Manager, open "Human Interface Devices".

Now unplug / plugin your device to see if you can see an entry being added removed / added to the list.

If no device is removed / added it is highly likely the panel is broken.

![Windows](https://github.com/DCSFlightpanels/DCSFlightpanels/blob/master/Documentation/wiki/hids.png)

You can also check each existing entries by double clicking on them.

![Windows](https://github.com/DCSFlightpanels/DCSFlightpanels/blob/master/Documentation/wiki/device_instance_path.png)

Check the VID and PID. Below are examples of the values used in DCSFP.

![Windows](https://github.com/DCSFlightpanels/DCSFlightpanels/blob/master/Documentation/wiki/VID.png)
![Windows](https://github.com/DCSFlightpanels/DCSFlightpanels/blob/master/Documentation/wiki/PID.png)


As can be seen this device is a  "Saitek" (0x6A3) panel of type "Saitek BIP Back Lit Panel" (0xB4E).  

VIDs and PIDs can be searched here :
[Online device database](https://the-sz.com/products/usbid/)