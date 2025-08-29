# Ventimate Tutorial

> **📱 Mobile Tip**: On mobile devices, tap any image to view it in full size in a new tab.

## Housing

Lay all the pieces on the table to create an overview of what you have:

![Overview of parts](images/tutorial/3-overview_parts.png)

Some of the pieces of wood may not entirely be cut through. Use a scalpel to finish the work of the laser cutter.

![Remaining cuts](images/tutorial/4-remaining_cuts.png)

Some laser cutters leave quite a bit of smoke. You can try removing this with a brush or a cloth damped with some benzine, but in my case, this did not help much.

![Cleaning with brush](images/tutorial/5-cleaning_brush.png)

The next step is to apply varnish. I applied only a very thin layer. If you apply varnish on one side of each part one by one, the sides will be dry by the time you start on the other side. Be careful when applying varnish around holes and other shapes, as the varnish easily accumulates on edges and in corners.

![Apply varnish](images/tutorial/7-apply_varnish.png)

Here you see some of the parts after I was finished.

![Varnish result](images/tutorial/8-varnish_result.png)

Next, insert the magnets. Be sure to insert each of them with the correct orientation. A good way to do this, is to keep them stuck to each other while inserting them. Be mindful when inserting the magnets in the lid, because of course, South will stick to North, and this determines the orientation of the lid when you are finished. All parts are symmetrical, so you can put them in both ways, but if you like one side a bit more than the other because, e.g., the wood has some damage, the orientation does matter.

![Put magnets](images/tutorial/9-put_magnets.png)

I stuck the lid to the other part to see if I succeeded in keeping all the orientations correctly.

![Check magnet polarity](images/tutorial/10-check_magnet_polarity.png)

After this, I glued the filter guides in the correct place.

![Glue filter guides](images/tutorial/11-glue_filter_guides.png)

Subsequently, I glued all the sides to each other. It is best to take a straight surface to which you press the bottom parts while glueing, such that when everything is glued together, the air purifier does not wobble. I used some leftover plywood for this which I held down with a filled water bottle. Be mindful with the order and orientation of the pieces. The picture below shows how the four pieces should be glued together.

![Glue sides](images/tutorial/12-glue_sides.png)
![Glue sides 2](images/tutorial/12-glue_sides_2.png)

While the glue is drying, apply the LEDs to the middle piece. Carefully cut the LED strip in four segments of three LEDs. Connect two connectors to three of the segments, and only one to the fourth. Cut three pieces of 6.5cm, and one piece of around 25cm of the LED cable. Then, carefully apply the LED segments on the piece that supports the filter. Put the filter already in place such that you do not accidentally stick the LEDs too close to the filter. Also ensure not to stick the LEDs over the edge of the wood. After you stuck the LEDs to the wood, insert the cable in the connectors of adjacent LED segments and firmly press the connector to close it and make good contact with the wire. Be sure that the orientation of the wire in each of the connectors is the same. The long wire segment goes to the first LED segment located next to the hole. This hole feeds the wire through the fan section to the electronics. The final result should be as in the picture below.

![Apply LEDs](images/tutorial/13-apply_leds.png)

Now attach the 4 outside pieces to the center pieces. Start by mounting the middle pieces to the outside piece that will have the OLED display, as shown in the picture below.
![Connect middle to sides](images/tutorial/18-Insert_middle_1.png)
Apply glue everywhere the wood touches each other, as shown below.
![Connect middle to sides 2](images/tutorial/18-Insert_middle_4.png)
Basically roll the outer parts around the middle secions, as shown in following figure.
![Connect middle to sides 2](images/tutorial/18-Insert_middle_2.png)

## ESPHome

For ESPHome configuration, please refer to the [Install](Install.md) guide to set up your device with the appropriate configuration file.

## Home Assistant

After setting up ESPHome, your Ventimate device will automatically be discovered by Home Assistant. You can then create automations and dashboards to control and monitor your air purifier.
