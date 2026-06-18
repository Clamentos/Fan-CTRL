# Fan-CTRL

A fully programmable PWM fan controller board for your desktop PC. It has 6 input channels and 8 output channels. The first 6 output channels take power from the inputs, while the last 2 take power from the provided 12V rail.

The board can be powered from the USB-C port (this option does not provide power to the last 2 fan output channels) or the 5 power pads (solder wires from a SATA cable).

![FANCTRL](./media/images/Fan-CTRL.png)
![FANCTRL_PCB](./media/images/Fan-CTRL-PCB.png)

*Board revision 1*

### Manufacturing

Production files are provided in the releases section. For JLCPCB, the following files can be used:

- ```Fan-CTRL_1.zip```: ZIP containing the gerber files.
- ```bom.csv```: The bill of materials CSV file.
- ```positions.csv```: The component placement position CSV file.
