![](https://vatdeg-sn3301.files.1drv.com/y3mZU0PDn1rtrgueccDWgcOZ3xzmfyq-DHW3FvTam3i6sZLS_NFr31d7xNhwd1S2_MNuRYjWe4RAEQdVSJQjrqDIHfOcxWoF0iTTFq6UxtHnQqm8Cz1kVxvURpUsdV2YnfmwelVQY3QVJ8E_vDG37eXyBb0JVX_R7U1sDERZ7ZodIU?width=660&height=376&cropmode=none)

<p>I’ve had a Current Cost Power Monitor for a number of years which worked well until we put solar on the roof.  The Current Cost can’t determine which direction the power is flowing and so power generation and consumption are added together on the Current Cost display rendering it unusable.</p>

<p>The solution I came up with is actually two projects that communicate via RF. </p>

<p>1.  Arduino Yun connects to the Current Cost via the USB port to capture power consumption. <br />
2.  Arduino Uno/Xino Basic for Atmel connects to a Xantrex Grid Tie Solar Inverter to capture power generation</p>

<p>Power consumption is calculated by the difference between the CurrentCost and the Xantrex Inverter.  Results are displayed via a LCD screen.</p>

<p>The code for the project can be found at <a href="https://github.com/triase/PowerMonitor_CC_Xantrex">https://github.com/triase/PowerMonitor_CC_Xantrex</a></p>

<p>Note that you could actually choose to only do one of these projects or take some of the concepts and solve a problem of your own.</p>

<p><strong>Project 1: House Power Monitor</strong></p>

<p>This project uses an Arduino Yun and a Python script to continually poll a Current Cost connected to the serial port. The Yun is a device that contains both an Arduino microprocessor and Linux operating system.</p>

<p><img alt="Yun-logicalview.jpg" src="https://5xqrha-sn3301.files.1drv.com/y3mka8JwbNj0ALkFQDCsVmqoCytems4x4tQUbjZ6YA_xCDp6WpHawc5TfyoUx2lPkzmFf2uysEvxmswaT1QniVQpIkG37JdVP7pk1yoqeDEhRLWARVjhaW4onKgFSDONP4aIhoYhr0fJeFmVdg5pYZhJw?width=558&amp;height=207&amp;cropmode=none" style="height:207px; width:558px" /></p>

<p><strong>How it works</strong></p>

<ol>
	<li>The Yun gets the Power value from the Current Cost.</li>
	<li>The Solar generation is received from the RF Receiver (Arduino UNO connected to Xantrex Invertor transmitting via RF)</li>
	<li>Power and solar values are written to a LCD, daily log file and sent to PVOutput.org website</li>
</ol>

<p><strong>Hardware/Parts List</strong></p>

<ul>
	<li>Arduino Yun</li>
	<li>16x2 LCD (Black on green so that backlight can be turned off)</li>
	<li>433Mhz RF Receiver</li>
	<li>Vero/Stripboard</li>
	<li>Trimmer Potentiometer</li>
	<li>Various hookup wire</li>
	<li>Micro SD card (Any size)</li>
	<li>Current Cost Envi Power Monitor with Serial-USB cable</li>
</ul>

<p><strong>Current Cost</strong></p>

<p>The first challenge, is to read the power from the Current Cost. Fortunately, a few people have already poked around the data coming out of a Current Cost and they have made their findings available on the internet. I have based my code on Jack Kelly’s found here - <a href="https://github.com/JackKelly/currentCostCosmTX">https://github.com/JackKelly/currentCostCosmTX</a></p>

<ol>
	<li>Get the Yun setup as per these <a href="https://www.arduino.cc/en/Guide/ArduinoYun">instructions</a> and update the firmware.</li>
	<li>Install the coreutils-stty package on the Yun</li>
	<li>Connect the Yun to your PC</li>
	<li>Connect the Current Cost to the Yun using the Current Cost supplied USB to Serial cable</li>
	<li>Test the connection using Putty</li>
</ol>

<p>From Putty or some other ssh client run the following commands</p>

<p>cd /dev<br />
stty -F ttyUSB0 speed 57600 raw cs8<br />
cat ttyUSB0<br />
You should see an XML line every 6 seconds. Press ctrl-c to exit</p>

<p><img alt="" src="https://qu9wqg-sn3301.files.1drv.com/y3mpEnrOZb36zr87tK4Ja2OaQxXJbqHA4dL9rnKTfTIPNPoS2CzI-uBtHNuOyhzbyhD-81Fhxxt_0IwMznJ2iL4enl6eJR0geTJhz1RnUBOe0y9tSWjI3Tl-k-N8XWXLn6yf6EnJs7YOUkICcf37gqMZQ?width=660&amp;height=384&amp;cropmode=none" style="height:384px; width:660px" /></p>

<p><strong>Construction</strong></p>

<p>It’s probably easier to assemble everything onto a breadboard before transferring to a vero board or other type of prototyping board. Wire up the Yun to the LCD, breadboard and RF Receiver as per the Fritzing diagram below. Install a SD card into the Yun and ensure that it gets mounted every time the Yun restarts.</p>

<p><img alt="" src="https://tktdeg-sn3301.files.1drv.com/y3mrE5E5Rh684_Gki3qogpAp-WdImLM6DPv-QrY8yxzg98eNVhUZF1gLhgBVVq76_qbmoaY5Aj1jnnL-lnRLE3uQI1G_MZmKGG3VL4d6L7MU2QOVlBywkcTWgJ_cL7K0GLMiIDSzAfEAVLmNOswIDt5LA?width=660&amp;height=321&amp;cropmode=none" style="height:321px; width:660px" /></p>

<p>Get yourself a PVOutput account.<br />
<a href="http://www.pvoutput.org/">http://www.pvoutput.org/</a></p>

<p><strong>Python scripts</strong></p>

<p>A Python script is used to continuously poll the usb/serial port and another to send the results to PVOutput.org. The following files need to be copied to the SD card. (it is better to store everything on the SD card to minimise issues during any future Yun firmware updates as all data gets erased). Use Winscp to copy the files.</p>

<p>Location of python scripts: /mnt/sda1/currentcost<br />
File Listing: config.xml, currentcost.py, currentcost.sh, pvoutput.sh, send_to_pvoutput.py</p>

<p>Edit config.xml to match your own settings.</p>

<p>The currentcost.py Python script will be called by the Bridge on the Yun, but you can manually run it for testing purposes with the following process</p>

<p>ssh to the Yun and do the following<br />
cd to /mnt/sda1/currentcost<br />
Type ./currentcost.py<br />
Wait for 30secs or so before pressing ctrl-c.</p>

<p>You should see a csv file with a date as the filename.<br />
Use cat to view the contents of the file</p>

<p><img alt="" src="https://hqk5yg-sn3301.files.1drv.com/y3mZnYVOK4RkLlTtlhlNquB3QhXtJUGiV1K8tVNMLgN0QNTqqjEW3fk-X2SurDgtciC8M62XFa3Qvq9dHLUZnGXJOdWbAF-6GzAG1foqk2uX1JDSGmX8sRzr4Au0QWxb6Ur_b1I6j_4Vj14GNXwHJUIxA?width=646&amp;height=274&amp;cropmode=none" style="height:274px; width:646px" /></p>

<p><strong>Arduino Sketch</strong></p>

<p>Upload the PowerMonitor_CC_Xantrex.ino sketch to the Yun<br />
The code for the project can be found at <a href="https://github.com/triase/PowerMonitor_CC_Xantrex">https://github.com/triase/PowerMonitor_CC_Xantrex</a></p>

<p><strong>Completed Project 1: House Power Monitor</strong></p>

<p><img alt="" src="https://uh3gba-sn3301.files.1drv.com/y3mgtJY0n-UUZEsmwS5GjyjmBUofkdWnQcHyqxOLN6H7Ib6w3GQ0kxNVh790eM2MoAIi-Vh9h1mH6lMQf8LeMwqm6VjzrFsTA1NK9aVwS8VUk6nfj0Wmv7kOV8jdNcQWSJgMrtwNMDKG1otUaaDA-1L-Q?width=660&amp;height=512&amp;cropmode=none" style="height:512px; width:660px" /><img alt="" src="https://uqkhpw-sn3301.files.1drv.com/y3mci_sJ7dudcw2jPYIIDFhVzuI3XJh9vM3MG4bvKQ6qoGNXXO7aGCZgg2i98YtZOC8JK4V0rnnx0PLA3w7rge2ol7qnVQjEvkBOzChXNCmwN2dUpAG4APn287bAxiPk3ql95ocEKIWSySsgOEVI6xwfQ?width=180&amp;height=256&amp;cropmode=none" style="height:255px; width:180px" /> <img alt="" src="https://gpsrvw-sn3301.files.1drv.com/y3mg81tdil0c7mNQUERGIpbJFukLbXgia3Pxe38K8yWAMkXcd8UaaPNTymCdY0KyzgRY22XWSKCM1fyBZRuxViTJ5wkyedc78dAUo7eulLRTWismw_M-J24UPRUOuKedJ9O91hb_CqzhLV0TxT6ry-w_w?width=189&amp;height=256&amp;cropmode=none" style="height:255px; width:189px" /></p>

<p> </p>

<p><strong>Project 2: Xantrex RF Transmitter</strong></p>

<p>This project reads the output from a Xantrex Solar Inverter and sends the value via RF to the Arduino Yun in Project 1.  It resides in the Xantrex weather proof box outside the house without any mains power.  I attempted to reduce power consumption by using a Xino Basic board and using sleep mode, but 4 AA batteries would only last about 4 days.  Last Christmas, we had some fairy lights fail and I’ve now created an off grid project by using a reprovisioned solar panel and Pololu Lipo charging circuit.</p>

<p><strong>How it works</strong></p>

<p>When there is enough light (according to the Light Dependent Resister LDR) the circuit turns on and turns off again when too dark.  The solar panel supplies power to the circuit and charges the Lipo battery when excess power is available.</p>

<p>The Arduino reads power generation from the Xantrex Invertor and sends the data across RF to the Arduino Yun inside the house (Project 1)</p>

<p><strong>Hardware/Parts list</strong></p>

<ul>
	<li>Xino Basic for ATMEL (DIY Arduino UNO Clone without power hungry components)</li>
	<li>433 RF Transmitter</li>
	<li>MiniIO RS232 to TTL converter</li>
	<li>Xantrex GT 2.8 Invertor (should work with any Xantrex with serial port)</li>
	<li>Serial Cable with male DB9 - pinouts are: pin 2 (Tx), pin 3 (Rx), pin 5 (ground).</li>
	<li>Solar panel (I used a reprovisioned Christmas Lights panel which measured 15v, 330mA unloaded in full sun)</li>
	<li>Freetronics 5v Voltage <a href="http://www.freetronics.com.au/products/poe-power-regulator-28v#.V4WNcbh942w">Regulator</a></li>
	<li>3.6v Lipo battery</li>
	<li>Pololu Solar Lipo Charger</li>
	<li>Pololu 5V Step-Up/Step-Down Voltage Regulator S10V4F5</li>
	<li>10k Resistor</li>
	<li>NPN Transistor</li>
	<li>Light Dependent Resistor (LDR)</li>
	<li>Various hookup wire</li>
	<li>USB – Serial connector to upload sketches</li>
</ul>

<p><strong>Construction</strong></p>

<p>It’s probably easier to assemble everything onto a breadboard before transferring to a vero board or other type of prototyping board.  Wire up the Xino and other components to the breadboard as per the Fritzing diagram below. </p>

<p><img alt="" src="https://rwtpta-sn3301.files.1drv.com/y3mk9b3eIORGUkXM75qBODWH-fAp3Gv6bSz0PPfl2DzXjhA_xthutXyDUr48uvSZg12MNas4uJs2buB7Iu65XwDYpslwNv88FOuHoteN41sSDyDvWvE8vi6glpMN4lYo7tHr-Z2InpUrgZDnFhigPTuww?width=660&amp;height=279&amp;cropmode=none" style="height:279px; width:658px" /></p>

<p><strong>Arduino Sketch</strong></p>

<p>Upload the Xantrex_RFTransmitter.ino sketch to the Xino<br />
The code for the project can be found at <a href="https://github.com/triase/PowerMonitor_CC_Xantrex">https://github.com/triase/PowerMonitor_CC_Xantrex</a></p>

<p><img alt="" src="https://5xqqha-sn3301.files.1drv.com/y3mVti0kLc6R6nZunSSwbGVYzoYRKmg9ev3bTCos2Q4q3Y_ikwQ1S7Ot8tysqA7tBHw1g32_U2Mn9lEjJlVCh9JENWo3GFVk9mcBf_PSm9t5o9bDpJbrJv39R_0BxtdN94VqyroRc_AFj1b-vFPkCNfdQ?width=256&amp;height=144&amp;cropmode=none" style="height:144px; width:256px" />  <img alt="" src="https://fslzna-sn3301.files.1drv.com/y3m28NZ0Tzo_-xkSv8oz4Tni6D_FJwe3YIeYpVhIDwAeOd2BWBz65ZmeP5rQaNNZe5i-fR7v7aauk63AO0ObHy9J-YteyjAQnw-OKFC5wPcqVGi5KVOCzQsveTy0utPCWG7jIuRejL-znsg723PJiyaAg?width=256&amp;height=144&amp;cropmode=none" style="height:144px; width:256px" /></p>

<p><img alt="" src="https://stab1w-sn3301.files.1drv.com/y3mjVKYqDrTbPdH9-FgNySD-M2RmHyUkYk_zKU8h6bHN28tKaa-QNNfpFdqWjEj7NEuvWMTBnEQ6-ejo85hZPhmdNNXAr_HbpG2SRRmseLkI4bzSXIUwD4Hxw0P4BWthPTt53KYnUVZLz6MTX2mJTd9mw?width=660&amp;height=371&amp;cropmode=none" style="height:371px; width:660px" /></p>

<p><strong>Future Improvements</strong></p>

<p>These two projects have had constant tweaks and have evolved over a 12 month period. The next things I’d like to work on are</p>

<ul>
	<li>Remove the Current Cost house monitor and use the Arduino Yun to capture the RF signal from the Current Cost transmitter in the switchboard. <a href="http://jack-kelly.com/taxonomy/term/121">http://jack-kelly.com/taxonomy/term/121</a></li>
	<li>Add an LED or 2 for a visual of power consumption/generation</li>
</ul>

<p><strong>References</strong></p>

<p>Current Cost<br />
<a href="http://currentcost.com/cc128/xml.htm">http://currentcost.com/cc128/xml.htm</a><br />
<a href="http://dalelane.co.uk/blog/?p=456">http://dalelane.co.uk/blog/?p=456</a><br />
<a href="https://code.google.com/archive/p/pycurrentcost/">https://code.google.com/archive/p/pycurrentcost/</a><br />
<a href="http://jack-kelly.com/hacking_the_current_cost">http://jack-kelly.com/hacking_the_current_cost</a><br />
<a href="https://github.com/JackKelly">https://github.com/JackKelly</a><br />
<a href="https://github.com/mapkyca/Current-Cost-EnviR">https://github.com/mapkyca/Current-Cost-EnviR</a></p>

<p>PVOutput References<br />
<a href="http://pvoutput.org">http://pvoutput.org</a><br />
<a href="https://code.google.com/archive/p/pvccupload/">https://code.google.com/archive/p/pvccupload/</a></p>

<p>Low Power<br />
<a href="https://github.com/petervojtek/diy/wiki/Arduino-with-Very-Low-Power-Consumption">https://github.com/petervojtek/diy/wiki/Arduino-with-Very-Low-Power-Consumption</a><br />
<a href="http://www.openhomeautomation.net/arduino-battery">http://www.openhomeautomation.net/arduino-battery</a><br />
<a href="http://www.ciseco.co.uk/content/?p=1987">http://www.ciseco.co.uk/content/?p=1987</a><br />
<a href="http://www.build-electronic-circuits.com/ldr-circuit-diagram/">http://www.build-electronic-circuits.com/ldr-circuit-diagram/</a></p>

<p>Solar Monitoring<br />
<a href="https://github.com/izy/xantrexlogger">https://github.com/izy/xantrexlogger</a></p>

<p>RF<br />
<a href="http://labalec.fr/erwan/?p=261">http://labalec.fr/erwan/?p=261</a><br />
<a href="http://forum.arduino.cc/index.php?topic=145648.0">http://forum.arduino.cc/index.php?topic=145648.0</a><br />
<a href="http://forum.arduino.cc/index.php?topic=45187.0">http://forum.arduino.cc/index.php?topic=45187.0</a><br />
<a href="http://stackoverflow.com/questions/25997262/virtualwire-separate-received-data">http://stackoverflow.com/questions/25997262/virtualwire-separate-received-data</a></p>

<p> </p>
