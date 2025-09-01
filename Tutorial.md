# Ventimate Tutorial

> **📱 Mobile Tip**: On mobile devices, tap any image to view it in full size in a new tab.

## Housing

Start by laying all the pieces on the table to create an overview of what you have:

![Overview of parts](images/tutorial/3-overview_parts.png)

Some of the wooden pieces may not be entirely cut through by the laser cutter. Use a scalpel to finish cutting these remaining connections.

![Remaining cuts](images/tutorial/4-remaining_cuts.png)

Some laser cutters leave quite a bit of smoke residue on the wood. You can try removing this with a brush or a cloth dampened with benzine, but in my case, this did not help much.

![Cleaning with brush](images/tutorial/5-cleaning_brush.png)

The next step is to apply varnish. Apply only a very thin layer. If you apply varnish to one side of each part one by one, the sides will be dry by the time you start on the other side. Be careful when applying varnish around holes and other shapes, as the varnish easily accumulates on edges and in corners.

![Apply varnish](images/tutorial/7-apply_varnish.png)

Here you can see some of the parts after the varnishing process is complete.

![Varnish result](images/tutorial/8-varnish_result.png)

Next, insert the magnets. Be sure to insert each of them with the correct orientation. A good way to do this is to keep them stuck to each other while inserting them. Be mindful when inserting the magnets in the lid, because South will stick to North, and this determines the orientation of the lid when you are finished. All parts are symmetrical, so you can orient them either way, but if you prefer one side over the other (for example, if the wood has some damage), the orientation does matter.

![Put magnets](images/tutorial/9-put_magnets.png)

Test the magnet alignment by sticking the lid to the other part to verify that all orientations are correct.

![Check magnet polarity](images/tutorial/10-check_magnet_polarity.png)

After this, glue the filter guides in the correct position.

![Glue filter guides](images/tutorial/11-glue_filter_guides.png)

Subsequently, glue all the sides to each other. It is best to use a straight surface against which you can press the bottom parts while gluing, so that when everything is glued together, the air purifier does not wobble. I used some leftover plywood for this, which I held down with a filled water bottle. Be mindful of the order and orientation of the pieces. The pictures below show how the four pieces should be glued together.

![Glue sides](images/tutorial/12-glue_sides.png)
![Glue sides 2](images/tutorial/12-glue_sides_2.png)

While the glue is drying, apply the LEDs to the middle piece. Carefully cut the LED strip into four segments of three LEDs each. Connect two connectors to three of the segments, and only one connector to the fourth segment. Cut three pieces of 6.5cm cable, and one piece of approximately 25cm of the LED cable. Then, carefully apply the LED segments to the piece that supports the filter. Place the filter in position to ensure you don't accidentally stick the LEDs too close to the filter. Also ensure the LEDs don't extend over the edge of the wood. After attaching the LEDs to the wood, insert the cable into the connectors of adjacent LED segments and firmly press the connector to close it and make good contact with the wire. Ensure that the wire orientation in each connector is consistent. The long wire segment connects to the first LED segment located next to the hole. This hole feeds the wire through the fan section to the electronics. The final result should look like the picture below.

![Apply LEDs](images/tutorial/13-apply_leds.png)

Now attach the 4 outer pieces to the center pieces. Start by mounting the middle pieces to the outer piece that will have the OLED display, as shown in the picture below.

![Connect middle to sides 1](images/tutorial/18-insert_middle_1.png)

Apply glue everywhere the wood pieces touch each other, as shown below.

![Connect middle to sides 2](images/tutorial/21-insert_middle_4.png)

Essentially, roll the outer parts around the middle sections, as shown in the following figure.

![Connect middle to sides 3](images/tutorial/19-insert_middle_2.png)

For the next step, have some small tie wraps ready to secure the housing while the glue is drying.

![Connect middle to sides 4](images/tutorial/23-tie_wraps_2.png)
When everything has dried, mount the fan in the housing using the M3x5mm self-tapping screws.

![Mount fan](images/tutorial/24-insert_fan.png)

Strip the wires of the LED strip and insert them into the terminals. Next, mount the terminal in the designated position using the M3x8mm self-tapping screws.

![Mount wire terminals](images/tutorial/25-insert_wire_terminals.png)

First mount the particulate matter sensor on the small holder using the M2x10mm round-headed hex bolts, then screw the holder into the designated position using M3x8mm self-tapping screws.

![Mount particulate matter sensor](images/tutorial/26-insert_pm_sensor.png)

The BME680 sensor is mounted by first connecting two M2x10mm round-headed hex bolts to the housing using two M2 nuts. Next, the BME680 can be mounted on the two bolts and secured using another two M2 nuts.

![Mount BME680](images/tutorial/27-insert_BME680.png)


## ESPHome

For ESPHome configuration, please refer to the [Install](Install.md) guide to set up your device with the appropriate configuration file.

## Home Assistant

After setting up ESPHome, your Ventimate device will automatically be discovered by Home Assistant. You can then create automations and dashboards to control and monitor your air purifier.
