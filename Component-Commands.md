<h1>Introduction</h1>
<p>Hardsploit was created to interact with components, chips of different sizes and purposes. All of them use specifics instructions to be able to communicate. Hardsploit offers the possibility to interact with different BUS.</p>
<h4>Be careful</h4>
<p>It can seems obvious but you need two things to interact with a target:</p>
<ul>
  <li>The Hardsploit board needs to be plugged to your computer and detected by the Hardsploit GUI</li>
  <li>The component you want to work with must be correctly wired to the Hardsploit board</li>
</ul>
<br>
<h1>SPI Bus</h1>
<br>
<h2>SPI Settings</h2>


<img src="uploads/5931c2f656e023e33b724f8c859c2ea8/spi_settings.png" />
![bus_settings](https://github.com/serma-safety-security/hardsploit-gui/assets/139353343/873a0baa-81c3-424c-9eed-01f9978e8fca)
![bus_settings](https://github.com/serma-safety-security/hardsploit-gui/assets/139353343/873a0baa-81c3-424c-9eed-01f9978e8fca)


<p>To avoid you re-writing the same data every time you launch Hardsploit to work on the same component, you can save some parameters in the database.</p>
<p>As always, you can find the right value by reading the datasheet of your SPI component</p>
<br>
<h2>SPI Commands</h2>
<p>Here you can find all the commands you saved with their names and global descriptions. You can filter the results by using the filter field in the top of the table.</p>
<img src="uploads/fed708c3b107f4188269ee7c4d45bccc/SPI_commands.png" />
<p>To create a new SPI command, click the "New Command" button at the bottom of the window.</p>
<img src="uploads/2734c0cd97985ce429de6a8d666065c4/SPI_command_editor.png" />
<p>At the top you can find</p>
<code>1. The details about what chip we are currently working with, the bus and because it's a new command we have nothing in "Current command"
2. Name of the command
3. Description of the command
</code>
<p>For the command bytes array:</p>
<code>1. The order represents the place of the byte in the array
2. The value in hexadecimal
3. The number of repetition to avoid creating a large number of row for the same byte
4. An optional description
</code>
<p>Bottom of the window:</p>
<code>1. If a row is selected you can clone it by using the "Clone" button
2. "Minus" button: Remove the selected row
3. "Plus" button: Add a new row at the bottom of the array with default values
  * If you have entered a string in the field, it will convert it in bytes in the table:
</code>
<p>When the command is ready, click the "Add" button to add it to the main table.</p>
<p>By clicking on your command name in the table you will have 4 options:</p>
<code>1. Execute: Send the command to Hardsploit
2. Edit: Edit your command
3. Delete: Delete your command and the associated bytes
4. Use as template: Use your command as a base to create another one
</code>
<h3>SPI Command Result</h3>
<p>If your command is correctly formated and saved you can execute it. Select your command in the Command Table and in the bottom list select "Execute". Then click the "Next" button.</p>
<p>You can then save the result in a binary file</p>
<br>
<h2>SPI Read</h2>
<h4>Be careful</h4>
<code>All the settings are required minus the read command</code>
<ol>
  <li>Choose an emplacement on your disk for the "result file"</li>
  <li>Select a type (Full read or Partial)</li>
  <li>Enter the start and stop address (If partial read)</li>
  <li>Click the "Read" button</li>
  <li>Wait for Hardsploit to finish the dump !</li>
</ol>
<br>
<h2>SPI Write</h2>
<h4>Be careful</h4>
<code>The mode, frequency, total size and SPI command read settings are required</code>
<ol>
  <li>Choose an emplacement on your disk for the "result file"</li>
  <li>Enter the start address</li>
  <li>Click the "Write" button</li>
  <li>Wait for Hardsploit to finish the dump !</li>
</ol>

<br>
<h1>I2C Bus</h1>
<h2>I2C Settings</h2>
<img src="uploads/d1f13b363d94e5999643d459f13d20ac/I2C_settings.png" />
<p>To avoid re-writing the same thing again and again every time you launch Hardsploit to work on the same component, you can save some parameters in the database.</p>
<ol>
  <li>The Write (W) base address</li>
  <li>The Read (R) base address</li>
  <li>The frequency</li>
  <li>The write page latency</li>
  <li>The page size</li>
  <li>The memory total size</li>
</ol>
<p>As always, you can find the right parameters by reading the datasheet of your I2C component</p>
<br>
<h2>I2C Bus Scan</h2>
<p>The I2C Bus Scan is an easy way to get the two bases addresses (R/W) of your component. If your component is correctly wired and Hardsploit board connected, just click the "Bus scan" button. Hardsploit will return you the Read and Write addresses you save in the appropriate fields.</p>
<br>
<h2>I2C Write</h2>
<h4>Be careful</h4>
<code>All the settings minus the read base address are required</code>
<ol>
  <li>(Partial write) Enter the start address</li>
  <li>Select the cfile to write</li>
  <li>Click the "Write" button</li>
  <li>Wait for Hardsploit to finish the flash</li>
</ol>
<br>
<h2>I2C Read</h2>
<h4>Be careful</h4>
<code>The write base address, the frequency and the total size settings are required</code>
<ol>
  <li>(Partial read) Enter the start address</li>
  <li>(Partial read) Enter the stop address</li>
  <li>Choose an emplacement on your disk to save the dump result</li>
  <li>Click the "Read" button</li>
  <li>Wait for Hardsploit to finish the dump !</li>
</ol>
<br>
<h2>I2C Commands</h2>
<img src="uploads/e390fed15570d46eef7fd7b6530ad547/I2C_commands.png" />