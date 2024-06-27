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
<img src="https://github.com/serma-safety-security/hardsploit-gui/assets/139353343/53b487c5-b9b2-43a0-b5b2-54b117f70fad" alt="Hardsploit Board">

<p>After creating your component, the Wiring module will take the shape of it and the number of pin to draw it, like in a datasheet:</p>
<img src="https://github.com/serma-safety-security/hardsploit-gui/assets/139353343/4e3c26a3-e643-4929-8bd3-5b34561ad019" alt="Wiring helper">

<h1>Wiring exemple</h1>
<p>
  For this example we are working on a <a href="http://ww1.microchip.com/downloads/en/DeviceDoc/21189T.pdf">24LC64 I²C </a> Memory. We will not go through the process of desoldering your component (not always needed). We assume it is already prepare to be connected.

  The package (datasheet):

</p>
<img src="" alt="">
<p>The chip:</p>
<img src="https://github.com/serma-safety-security/hardsploit-gui/assets/139353343/00fb94c9-0879-479e-b5ac-9ace46ac4770" alt="" width="250">
<p>First, we open the Wiring Helper of our component by clicking on the component reference in the main table, then by selecting the "Wiring" option and "Next"</p>
<img src="https://github.com/serma-safety-security/hardsploit-gui/assets/139353343/4bbbfeb5-de4c-4d66-8e3e-90d9d1924831" alt="">

<p>Here is the representation of our component:</p>
<img src="https://github.com/serma-safety-security/hardsploit-gui/assets/139353343/bab2637c-1f44-4e71-9aed-1e438c12e223" alt="">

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
<img src="https://github.com/serma-safety-security/hardsploit-gui/assets/139353343/1bc939e6-7e40-4da1-903b-89194400a8b9" alt="">

<h1>Power connectivity</h1>
<br>
<p>To power your component, you can find headers on both sides of the Hardsploit board.</p>
<ul>
  <li>Top header -> 5.0V</li>
  <li>Middle header -> 3.3V</li>
  <li>Bottom header -> 0V / GND</li>
</ul>