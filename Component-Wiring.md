<h1>Introduction</h1>
<br>
<p>
  The Hardsploit wiring module was created to help you connect your component on our board.

  You can find 64 pins corresponding to different signals for different buses. For each pins, an associated led that will turn on when you need to use it.

</p>
<br>
<code>  /!\ You need to connect the Hardsploit board to you computer in order to use the wiring helper</code>
<br>
<br>
<img src="uploads/82aca54938e925285249dbad9a9fdd8c/component-wiring-leds.png" alt="Hardsploit Board">
<p>After creating your component, the Wiring module will take the shape of it and the number of pin to draw it, like in a datasheet:</p>
<img src="uploads/8c1c507c00db50edcf4ed92a09063c22/wiring_helper.png.png" alt="Wiring helper">

<h1>Wiring exemple</h1>
<p>
  For this example we are working on a <a href="http://ww1.microchip.com/downloads/en/DeviceDoc/21189T.pdf">24LC64 I²C </a> Memory. We will not go through the process of desoldering your component (not always needed). We assume it is already prepare to be connected.

  The package (datasheet):

</p>
<img src="uploads/6a9e3ee37262fbaf035d6432b5ab6757/component-wiring-i2c.png" alt="">
<p>The chip:</p>
<img src="uploads/bb221ab2c65d61bb869315e43a47f643/training_board.jpg" alt="" width="250">
<p>First, we open the Wiring Helper of our component by clicking on the component reference in the main table, then by selecting the "Wiring" option and "Next"</p>
<img src="uploads/eaee0d9afaad70df162459b68eab6491/i2c_chip_management.png" alt="">
<p>Here is the representation of our component:</p>
<img src="uploads/7f2b01cc747efe516175c55936c759e0/i2c_wiring_helper.png.png" alt="">

<hr>
<h3>Remember</h3>
<p>Hardsploit wiring helper will not help you found the VCC signals to power your component</p>
<hr>
<p>
  Each signal different to "NA" have a corresponding led / header on the Hardsploit board. By entering the wiring mode, all the led should turned off.

For our component we have 2 pins to connect:

</p>
<ul>
  <li>The clock (I2C_CLK)</li>
  <li>The SDA</li>
</ul>
<p>Now just click on the signal name / signal number you want to connect and look at the result directly on the Hardsploit board.</p>
<img src="uploads/72769f651d99bef7e75811877ae23fe0/component_wiring_click.png" alt="">
<h1>Power connectivity</h1>
<br>
<p>To power your component, you can find headers on both sides of the Hardsploit board.</p>
<ul>
  <li>Top header -> 5.0V</li>
  <li>Middle header -> 3.3V</li>
  <li>Bottom header -> 0V / GND</li>
</ul>