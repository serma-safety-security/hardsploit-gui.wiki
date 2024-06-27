<p>The component creation window can be resumed with a simple sentence:</p>
<code>"Read the Datasheet."</code>
<br>
<br>
<p>You may know that every component you can find on an electronic circuit have it's own unique characteristics. In fact by reading the chip reference and searching for this term on your favorite search engine, you will have strong chance to find the datasheet you need. Inside it, all you have to know about your component.</p>
<img src="https://github.com/serma-safety-security/hardsploit-gui/assets/139353343/35d4b9e7-069f-4a59-b649-afbbac811a63">
<br>
<p>Now let's see what we need to know about your target.</p>
<img src="https://github.com/serma-safety-security/hardsploit-gui/assets/139353343/7d0eec7e-c49d-46a9-b5a5-8960a5f12c6f">
<h4>Basic characteristics</h4>
<p>It's pretty easy, as always all is in the datasheet:</p>
<img src="https://github.com/serma-safety-security/hardsploit-gui/assets/139353343/c9a1bb92-0805-442b-ad7f-944e9c9d52e1" alt="Datasheet">

<ol>
  <li>The Manufacturer</li>
  <li>The component type</li>
  <li>The component reference</li>
  <li>The component voltage (here between 2.5V & 5.5V)</li>
</ol>
<p>
  The "Description" field is here to let you take notes about this component.

You can find existing Manufacturer or Type that you can use in the lists
</p>
<div>
  <h5>Please be careful</h5>
  <code>/ ! \ By deleting a Type / Manufacturer you will delete all the components linked to him / ! \</code>
</div>
<br>
<h4>Package informations</h4>
<p>Before creating a new package, check in the list if yours doesn't already exists. If not, you can create a new one just by completing the fields with the right data. The new package will be saved with your chip and you will be able to use it again for another component later. If something went wrong with one of your package, you can delete it by using the button on the side of the list after selecting your package</p>
<div>
  <h5>Please be careful</h5>
  <code>/ ! \ By deleting a specific package you will delete all the components linked to him / ! \</code>
</div>
<br>
<p>Let's create a new package ! If you take a look at your datasheet you may find something like this:</p>
<img src="https://github.com/serma-safety-security/hardsploit-gui/assets/139353343/5d88a463-bdbe-4eb5-bea9-24d4a19c2716" alt="Package type">
<p>This is what are looking for:</p>
<ol>
  <li>Package name</li>
  <li>Number of pins (total)</li>
  <li>Signal name (we don't need this information now but you will need it in the pin section later)</li>
  <li>The shape, here rectangular. If your chip have pins on the top and bottom side too, choose the square option</li>
</ol>
<br>
<h4>Pins</h4>
<p>
  The "Pin" part is composed of one single table. The row number depends on the number assigned in the "Package pin number" field. It can be changed every time. To complete this tab, we take back our package description in the datasheet.

We know that we are working with an SPI memory (the BUS). When a bus is selected the signal list is automatically updated with the required signals
</p>
<img src="https://github.com/serma-safety-security/hardsploit-gui/assets/139353343/4db3df27-e915-4a44-b1d6-d0649f1798dd">
<p>
  Sometimes, to interact with a component you will not need to precise all the pins. Just the one that are proposed in the signal list. Put the pin you don't need on the "NA" (Non assigned) bus or let the bus on the default option "Bus...". Hardsploit will directly set it on NA when saving the component

Here is the result for the six first pins:
</p>
<img src="https://github.com/serma-safety-security/hardsploit-gui/assets/139353343/fa88d24f-5251-413f-b8e3-395c438c856d" alt="">

<p>
  If you don't find the VCC signal it's normal as he will not be managed by the wiring helper module. The VCC have it's own headers directly on the Hardsploit board sides so you don't need to precise it at the component creation step.

We are ready to save our component, just click the "Add" button. If all goes right your new component should appear in the main window table. If you have an error it may be caused by a component reference that already exists in your database
</p>