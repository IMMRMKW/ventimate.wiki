# Ventimate Tutorial

<style>
.responsive-image {
  display: block;
  margin: 20px auto;
  max-width: 100%;
  height: auto;
  cursor: pointer;
  box-shadow: 0 4px 8px rgba(0,0,0,0.2);
  border-radius: 8px;
  transition: transform 0.3s ease;
}

.responsive-image:hover {
  transform: scale(1.02);
}

/* Mobile screens - use smaller images */
@media (max-width: 768px) {
  .responsive-image {
    max-width: 90vw;
  }
}

/* Desktop screens - larger images */
@media (min-width: 769px) {
  .responsive-image {
    max-width: 90vw;
  }
}

.image-caption {
  text-align: center;
  font-style: italic;
  color: #666;
  margin-top: 5px;
  margin-bottom: 20px;
}

/* Modal styles */
.modal {
  display: none;
  position: fixed;
  z-index: 1000;
  left: 0;
  top: 0;
  width: 100%;
  height: 100%;
  overflow: auto;
  background-color: rgba(0,0,0,0.8);
  align-items: center;
  justify-content: center;
}

.modal-content {
  margin: auto;
  display: block;
  max-width: 90%;
  max-height: 90%;
  width: auto;
  height: auto;
  border-radius: 8px;
}

.modal-content, #caption {
  animation-name: zoom;
  animation-duration: 0.3s;
}

@keyframes zoom {
  from {transform: scale(0)} 
  to {transform: scale(1)}
}

.close {
  position: absolute;
  top: 15px;
  right: 35px;
  color: #f1f1f1;
  font-size: 40px;
  font-weight: bold;
  transition: 0.3s;
  cursor: pointer;
}

.close:hover,
.close:focus {
  color: #bbb;
  text-decoration: none;
}
</style>

## Housing

Lay all the pieces on the table to create an overview of what you have:

<picture onclick="openModal('modal1', this)">
  <source media="(max-width: 768px)" srcset="images/tutorial/thumbnails/3-overview_parts.png">
  <img src="images/tutorial/3-overview_parts.png" alt="Overview of parts" class="responsive-image">
</picture>
<div class="image-caption">Overview of parts</div>

Some of the pieces of wood may not entirely be cut through. Use a scalpel to finish the work of the laser cutter.

<picture onclick="openModal('modal2', this)">
  <source media="(max-width: 768px)" srcset="images/tutorial/thumbnails/4-remaining_cuts.png">
  <img src="images/tutorial/4-remaining_cuts.png" alt="Remaining cuts" class="responsive-image">
</picture>
<div class="image-caption">Remaining cuts to finish</div>

Some laser cutters leave quite a bit of smoke. You can try removing this with a brush or a cloth damped with some benzine, but in my case, this did not help much.

<picture onclick="openModal('modal3', this)">
  <source media="(max-width: 768px)" srcset="images/tutorial/thumbnails/5-cleaning_brush.png">
  <img src="images/tutorial/5-cleaning_brush.png" alt="Cleaning brush" class="responsive-image">
</picture>
<div class="image-caption">Cleaning with brush</div>

The next step is to apply varnish. I applied only a very thin layer. If you apply varnish on one side of each part one by one, the sides will be dry by the time you start on the other side. Be careful when applying varnish around holes and other shapes, as the varnish easily accumulates on edges and in corners.

<picture onclick="openModal('modal4', this)">
  <source media="(max-width: 768px)" srcset="images/tutorial/thumbnails/7-apply_varnish.png">
  <img src="images/tutorial/7-apply_varnish.png" alt="Apply varnish" class="responsive-image">
</picture>
<div class="image-caption">Applying varnish</div>

Here you see some of the parts after I was finished.

<picture onclick="openModal('modal5', this)">
  <source media="(max-width: 768px)" srcset="images/tutorial/thumbnails/8-varnish_result.png">
  <img src="images/tutorial/8-varnish_result.png" alt="Varnish result" class="responsive-image">
</picture>
<div class="image-caption">Varnish result</div>

Next, insert the magnets. Be sure to insert each of them with the correct orientation. A good way to do this, is to keep them stuck to each other while inserting them. Be mindful when inserting the magnets in the lid, because of course, South will stick to North, and this determines the orientation of the lid when you are finished. All parts are symmetrical, so you can put them in both ways, but if you like one side a bit more than the other because, e.g., the wood has some damage, the orientation does matter.

<picture onclick="openModal('modal6', this)">
  <source media="(max-width: 768px)" srcset="images/tutorial/thumbnails/9-put_magnets.png">
  <img src="images/tutorial/9-put_magnets.png" alt="Put magnets" class="responsive-image">
</picture>
<div class="image-caption">Inserting magnets</div>

I stuck the lid to the other part to see if I succeeded in keeping all the orientations correctly.

<picture onclick="openModal('modal7', this)">
  <source media="(max-width: 768px)" srcset="images/tutorial/thumbnails/10-check_magnet_polarity.png">
  <img src="images/tutorial/10-check_magnet_polarity.png" alt="Check magnet polarity" class="responsive-image">
</picture>
<div class="image-caption">Checking magnet polarity</div>

After this, I glued the filter guides in the correct place.

<picture onclick="openModal('modal8', this)">
  <source media="(max-width: 768px)" srcset="images/tutorial/thumbnails/11-glue_filter_guides.png">
  <img src="images/tutorial/11-glue_filter_guides.png" alt="Glue filter guides" class="responsive-image">
</picture>
<div class="image-caption">Gluing filter guides</div>

Subsequently, I glued all the sides to each other. It is best to take a straight surface to which you press the bottom parts while glueing, such that when everything is glued together, the air purifier does not wobble. I used some leftover plywood for this which I held down with a filled water bottle.

<picture onclick="openModal('modal9', this)">
  <source media="(max-width: 768px)" srcset="images/tutorial/thumbnails/12-glue_sides.png">
  <img src="images/tutorial/12-glue_sides.png" alt="Glue sides" class="responsive-image">
</picture>
<div class="image-caption">Gluing sides together</div>

While the glue is drying, apply the LEDs to the middle piece. Carefully cut the LED strip in four segments of three LEDs. Connect two connectors to three of the segments, and only one to the fourth. Cut three pieces of 6.5cm, and one piece of around 25cm of the LED cable. Then, carefully apply the LED segments on the piece that supports the filter. Put the filter already in place such that you do not accidentally stick the LEDs too close to the filter. Also ensure not to stick the LEDs over the edge of the wood. After you stuck the LEDs to the wood, insert the cable in the connectors of adjacent LED segments and firmly press the connector to close it and make good contact with the wire. Be sure that the orientation of the wire in each of the connectors is the same. The long wire segment goes to the first LED segment located next to the hole. This hole feeds the wire through the fan section to the electronics. The final result should be as in the picture below.

<picture onclick="openModal('modal10', this)">
  <source media="(max-width: 768px)" srcset="images/tutorial/thumbnails/13-apply_leds.png">
  <img src="images/tutorial/13-apply_leds.png" alt="Apply LEDs" class="responsive-image">
</picture>
<div class="image-caption">Applying LED strips</div>

## ESPHome

For ESPHome configuration, please refer to the [Install](Install.md) guide to set up your device with the appropriate configuration file.

## Home Assistant

After setting up ESPHome, your Ventimate device will automatically be discovered by Home Assistant. You can then create automations and dashboards to control and monitor your air purifier.

<!-- Modal for image viewing -->
<div id="imageModal" class="modal" onclick="closeModal()">
  <span class="close" onclick="closeModal()">&times;</span>
  <img class="modal-content" id="modalImage">
</div>

<script>
function openModal(modalId, element) {
  var modal = document.getElementById('imageModal');
  var modalImg = document.getElementById('modalImage');
  var img = element.querySelector('img');
  
  modal.style.display = 'flex';
  modalImg.src = img.src;
  modalImg.alt = img.alt;
}

function closeModal() {
  document.getElementById('imageModal').style.display = 'none';
}

// Close modal when clicking outside the image
document.getElementById('imageModal').addEventListener('click', function(e) {
  if (e.target === this) {
    closeModal();
  }
});

// Close modal with Escape key
document.addEventListener('keydown', function(e) {
  if (e.key === 'Escape') {
    closeModal();
  }
});
</script>
