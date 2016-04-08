# Tool Length Sensor

It's a simple [microswitch](http://www.ebay.com/itm/140799200298). 

* This switch is screwed on the side of our PNP Platform.
* The x-y position are saved in macro//widget

Flow:
* move to secure height & x-y position
* touchprobe via microswitch
* Set this to G55 as zero

Now we can use the distance n Z between G54 and G55, to calculate the correct Zero point at PCB Surface.

