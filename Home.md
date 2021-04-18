Welcome to the nand_programmer wiki!

<h1>Table of contents</h1>

<ol>
  <li><a href="#faq">FAQ</a></li>
  <li><a href="#pcb">PCB</a></li>
  <li><a href="#conponents">Board components</a></li>
  <li><a href="#soldering">Soldering</a></li>
  <li><a href="#burn_firmware">Burn firmware</a></li>
  <li><a href="#add_nand_chip">Add new parallel NAND chip</a></li>
  <li><a href="#add_spi_chip">Add new SPI chip</a></li>
  <li><a href="#nand_chip_connection">Parallel NAND chip connection</a></li>
  <li><a href="#spi_chip_connection">SPI chip connection</a></li>
  <li><a href="#programmer_settings">Programmer settings</a></li>
  <li><a href="#programmer_operations">Programmer operations</a></li>
  <li><a href="Build">Software build</a></li>
  <li><a href="KiCad">PCB changes (KiCad)</a></li>
</ol>

<a name="faq"/>
<h1>FAQ</h1>
<ul>
  <li>
    <h3>Error: "Failed to open /dev/ttyACM0: Permission denied"</h3>
    Run NANDO as root or add following udev rule for permanent configuration:<br />
    <b>/etc/udev/rules.d/50-nando.rules</b>
    <pre>SUBSYSTEMS=="usb", ATTRS{idVendor}=="0483", ATTRS{idProduct}=="5740", MODE:="0666"</pre>
  </li>
  <li>
    <h3>Error: "Failed to open /dev/ttyACM0: Device or resource busy"</h3>
    Modem manager tries to detect USB device. Wait a minute or stop Modem manager:
    <pre>sudo service ModemManager stop</pre>
  </li>
  <li>
    <h3>Read ID shows 0xFF 0xFF..., 0xFE 0xFE... or other pattern</h3>
    The chip is not properly connected to the board. The problem can be one of the following:<br />
    - TSOP-48 socket does not provide reliable connection for unsoldered NAND because pins are not flat.
    Try to use a "soldering adapter" or adjust NAND in the socket.<br />
    - No connection between MCU and adapter/NAND. Try to check connections by tester.<br />
    - Stray capacitance. Make sure no flux leftovers after soldering.<br />
    - Chip is not supported. Check pinout and voltage are supported.<br />
    - Wrong configuration. If a new chip was added make sure configuration is correct.<br />
  </li>
  <li>
    <h3>Which MCUs project supports?</h3>
    Currently only one MCU STM32F103VCT6 is supported. The project can be ported to MCU which contains FSMC and SPI interfaces, 256MB flash and 64 SRAM.
  </li>
</ul>

<a name="pcb"/>
<h1>PCB</h1>
<ul>
  <li>Download Gerber files from <a href="https://drive.google.com/drive/folders/1zLtebfLW6CxaWMq0rr4EfEPmeXfGk-7n?usp=sharing">Google Drive</a> release/nando-x.x.x/PCB/gerber/</li>
  <li>Register on one of the PCB manufacture websites, for example, https://jlcpcb.com/</li>
  <li>Create order and load gerber files.</li>
  <li>Configure PCB parameters as in following example:<br />
  <img src="img/jlcpcb.jpeg"><br />
</ul>

The received PCBs:<br />
<img src="img/pcbs.jpeg" width="800">

<a name="conponents"/>
<h1>Board components</h1>
The release directory on Google Drive contains a BOM.html (bill of materials) file. The file has a list of required parts for the device.
BOM.html provides https://www.farnell.com/ references so you can find parts by ID and order on this website or find analog on local store.<br /><br />
The device is based on STM32F103VCT6 in LQFP100 package with 256KB flash and 48KB SRAM.
The other MCUs are not supported because firmware HAL supports only current family.
In some cases it is not theoretically possible to port to another MCU due to flash memory size (<256 KB) or missing FSMC as in STM32F103Vx.<br /><br />
The crystal is in HC49-SD package, 8MHz and 18pF load capacitance.
If clystal with the same load capacitance is missing the other one can be taken. The values of load capacitors should be fixed as follows:<br />
Cl1 = Cl2 = 2 * (Cl - Cs) = 2 * (18pF - 3pF) = 30pF<br />
Cl1 = Cl2 = 2 * (Cl - Cs) = 2 * (16pF - 3pF) = 26pF.<br />
where Cl1,Cl2 - load capacitors value for crystal; Cl - load capacitance from datasheet; Cs - stray capacitance of the PCB, approximate value.<br />
Resistors, capacitors, LEDs are in the 0805 package. Pinheaders with 2.54mm step.<br />
Parts for adapters are not included in the BOM file but it is just a few pinheaders and TSOP-48 socket. TSOP-48 socket can be bought on https://www.ebay.com.
Another option is to order a TSOP-48 adapter for TL866.<br />
<img src="img/tl_adapter.jpeg" width="400">

<a name="soldering"/>
<h1>Soldering</h1>
The board can be soldered using regular soldering iron. The only requirement is to clean flux (even if it is "no-clean") by chemicals such as "kontakt u" or ultrasonic bath.
Otherwise there will be high stray capacitance and the device will not work as expected.
The schematic is available on Google Drive release directory.<br />
<img src="img/board.jpeg" width="800">

<a name="burn_firmware"/>
<h1>Burn firmware</h1>
The STM32 MCU firmware can be burned using ST-Link or USB-UART adapter. Programming via USB is not supported on STM32F103.
<h2>ST-Link (SWD)</h2>
The device firmware is burned using ST-Link V2. <br />
<img src="img/st-link-v2.jpeg"> 

ST-Link is connected to the board's SWD pins as shown below.
Brand-new MCU may require to be powered on with connected BOOT0 pins and sometimes additionally with RST pins (available in new PCB).
After programming BOOT0 and RST pins must be unconnected.<br />
<img src="img/board_swd.jpeg" width="800">

<h2>ST-Link Ubuntu software</h2>
<ul>
  <li>sudo apt-get install libusb-1.0-0-dev</li>
  <li>git clone https://github.com/texane/stlink.git</li>
  <li>cd stlink/</li>
  <li>mkdir -p build && cd build</li>
  <li>cmake -DCMAKE_BUILD_TYPE=Release ..</li>
  <li>sudo make install</li>
  <li>sudo cp ../etc/udev/rules.d/* /etc/udev/rules.d/</li>
  <li>sudo udevadm control --reload-rules</li>
  <li>sudo udevadm trigger</li>
  <li>Connect ST-Link to board.</li>
  <li>Download firmware from Google Driver release directory.</li>
  <li>st-flash write nando_fw.bin 0x8000000</li>
</ul>

<h2>ST-Link Ubuntu/Windows/Mac STM32CubeProgrammer software</h2>
<ul>
  <li>Download and install STM32CubeProgrammer from https://www.st.com or Google Driver tools directory.</li>
  <li>Download firmware from Google Driver release directory.</li>
  <li>Write firmware using STM32CubeProgrammer programmer.<br />
  <img src="img/stm_cube_programmer.jpeg">
  </li>
</ul>

<h2>USB-UART adapter</h2>
USB-UART adapter is connected to the board's UART pins as shown below. The board needs to be powered on with connected BOOT0 pins and sometimes additionally with RST pins (available in new PCB).
After programming BOOT0 and RST pins must be unconnected.<br />
<img src="img/board_uart.jpeg" width="800"><br />
<img src="img/usb_serial.jpeg" width="800">

<h2>USB-UART adapter Ubuntu/Windows/Mac STM32CubeProgrammer software</h2>
<ul>
  <li>Download and install STM32CubeProgrammer from https://www.st.com or Google Driver tools directory.</li>
  <li>Download firmware from Google Driver release directory.</li>
  <li>Write firmware using STM32CubeProgrammer programmer. On Linux permission for /dev/ttyUSBx must be granted (sudo chmod 777 /dev/ttyUSB0).<br />
  <img src="img/stm_cube_programmer_uart.jpeg"><br />
  </li>
</ul>

<a name="add_nand_chip"/>
<h1>Add new parallel NAND chip</h1>
Open <i>Settings - Parallel chip database</i> and add chip parameters from datasheet.</br>
<ul>
  <li><i>Name</i> - name of chip.</li>
  <li><i>Page Size</i> - page size in bytes without spare area (hexadecimal).</li>
  <li><i>Block Size</i> - block size in bytes without spare area (hexadecimal).</li>
  <li><i>Total Size</i> - total size in bytes without spare area (hexadecimal).</li>
  <li><i>Spare Size</i> - spare size in bytes (hexadecimal).</li>
  <li><i>BB mark off.</i> - the offset of byte in the spare area which contains bad block mark. The block is considered as bad if the byte contains non 0xFF value. The offset starts from 0.</li>
  <li><i>tCS</i> - Chip Enable (CE) setup time (ns).</li>
  <li><i>tCLS</i> - Command Latch Enable (CLE) setup time (ns).</li>
  <li><i>tALS</i> - Address Latch Enable (ALE) setup time (ns).</li>
  <li><i>tCLR</i> - Command Latch Enable (CLE) to Read Enable (RE) delay (ns).</li>
  <li><i>tAR</i> - Address Latch Enable (ALE) to Read Enable (RE) delay (ns).</li>
  <li><i>tWP</i> - Write Enable (WE) pulse width (ns).</li>
  <li><i>tRP</i> - Read Enable (RE) pulse width (ns).</li>
  <li><i>tDS</i> - Data setup time (ns).</li>
  <li><i>tCH</i> - Chip Enable (CE) hold time (ns).</li>
  <li><i>tALH</i> - Address Latch Enable (ALE) hold time (ns).</li>
  <li><i>tWC</i> - Write cycle time (ns).</li>
  <li><i>tRC</i> - Read cycle time (ns).</li>
  <li><i>tREA</i> - (RE) access time (ns).</li>
  <li><i>Row cycles</i> - number of clock cycles required to program row address.</li>
  <li><i>Col. cycles</i> - number of clock cycles required to program column address.</li>
  <li><i>Read 1 com.</i> - command to read page 1st clock cycle (hexadecimal).</li>
  <li><i>Read 2 com.</i> - command to read page 2nd clock cycle (hexadecimal). Optional (-).</li>
  <li><i>Read spr. com.</i> - command to read spare area (hexadecimal). Optional (-).</li>
  <li><i>Read ID com.</i> - command to read chip ID (hexadecimal).</li>
  <li><i>Write 1 com.</i> - command to program page 1st cycle (hexadecimal).</li>
  <li><i>Write 2 com.</i> - command to program page 2nd cycle (hexadecimal). Optional (-).</li>
  <li><i>Erase 1 com.</i> - command to erase block 1st cycle (hexadecimal).</li>
  <li><i>Erase 2 com.</i> - command to erase block 2nd cycle (hexadecimal). Optional (-).</li>
  <li><i>Status com.</i> - status command (hexadecimal).</li>
  <li><i>ID1</i> - 1st chip ID - manufacturer (hexadecimal).</li>
  <li><i>ID2</i> - 2nd chip ID - device ID (hexadecimal). Optional (-).</li>
  <li><i>ID3</i> - 3rd chip ID (hexadecimal). Optional (-).</li>
  <li><i>ID4</i> - 4th chip ID (hexadecimal). Optional (-).</li>
  <li><i>ID5</i> - 5th chip ID (hexadecimal). Optional (-).</li>
</ul>

Example Samsung K9F1G08U0E:<br />
<img src="img/parallel_nand_chip_db1.jpeg"><br />
<img src="img/parallel_nand_chip_db2.jpeg"><br />
<img src="img/parallel_nand_chip_db3.jpeg"><br />
<img src="img/parallel_nand_datasheet1.jpeg"><br />
<img src="img/parallel_nand_datasheet2.jpeg"><br />
<img src="img/parallel_nand_datasheet3.jpeg"><br />
<img src="img/parallel_nand_datasheet4.jpeg"><br />
<img src="img/parallel_nand_datasheet5.jpeg"><br />
<img src="img/parallel_nand_datasheet6.jpeg"><br />
<img src="img/parallel_nand_datasheet7.jpeg"><br />

<a name="add_spi_chip"/>
<h1>Add new SPI chip</h1>
Open <i>Settings - SPI chip database</i> and add chip parameters from datasheet.</br>
<ul>
  <li><i>Name</i> - name of chip.</li>
  <li><i>Page Size</i> - page size in bytes (hexadecimal).</li>
  <li><i>Block Size</i> - block size in bytes (hexadecimal).</li>
  <li><i>Total Size</i> - total size in bytes (hexadecimal).</li>
  <li><i>Page off.</i> - page address offset in whole address. The whole address consists of page address and byte address.</li>
  <li><i>Read com.</i> - command to read page (hexadecimal).</li>
  <li><i>Read ID com.</i> - command to chip ID (hexadecimal).</li>
  <li><i>Write com.</i> - command to write page (hexadecimal).</li>
  <li><i>Write en. com.</i> - command to enable page write (hexadecimal). Optional (-).</li>
  <li><i>Erase com.</i> - command to erase block (hexadecimal).</li>
  <li><i>Status com.</i> - command to read status (hexadecimal).</li>
  <li><i>Busy bit</i> - bit number of busy bit in status register (starts from 0).</li>
  <li><i>Busy bit state</i> - state of busy bit in status register when chip is in busy state (0/1).</li>
  <li><i>Freq. (kHz)</i> - maximum clock frequency for all commands (kHz).</li>
  <li><i>ID1</i> - 1st chip ID - manufacturer (hexadecimal).</li>
  <li><i>ID2</i> - 2nd chip ID - device ID (hexadecimal). Optional (-).</li>
  <li><i>ID3</i> - 3rd chip ID (hexadecimal). Optional (-).</li>
  <li><i>ID4</i> - 4th chip ID (hexadecimal). Optional (-).</li>
  <li><i>ID5</i> - 5th chip ID (hexadecimal). Optional (-).</li>
</ul>

Example Samsung AT25SF041:<br />
<img src="img/spi_chip_db1.jpeg"><br />
<img src="img/spi_chip_db2.jpeg"><br />
<img src="img/spi_datasheet1.jpeg"><br />
<img src="img/spi_datasheet2.jpeg"><br />
<img src="img/spi_datasheet3.jpeg"><br />
<img src="img/spi_datasheet4.jpeg"><br />
<img src="img/spi_datasheet5.jpeg"><br />

<a name="nand_chip_connection"/>
<h1>Parallel NAND chip connection</h1>
Parallel NAND chip can be connected to NANDO using a socket adapter or soldered adapter. Soldered adapter provides a more reliable connection. In most cases simple connection with wires will not work.<br/>
Make sure keys of adapter and board match:<br/>
<img src="img/parallel_nand_connection1.jpeg" width="800"><br /><br />
At the moment NANDO supports 3.3V 8-bit parallel NAND with following pinout:<br />
<img src="img/parallel_nand_pinout.jpeg"><br />

<a name="spi_chip_connection"/>
<h1>SPI chip connection</h1>
NANDO supports 3.3V SPI chip programming. The chip can be connected by wires or using adapter according to following schema:<br />
<img src="img/spi_chip_connection.jpeg" width="800"><br /><br />
Make sure RESET and WP are connected to VCC.<br />
<img src="img/spi_chip_connection2.jpeg"><br />
Currently one soldering adapter is available for following pinout:<br />
<img src="img/spi_chip_pinout.jpeg"><br />
<img src="img/spi_chip_connection3.jpeg" width="800"><br />

<a name="programmer_settings"/>
<h1>Programmer settings</h1>
<ul>
  <li><i>USB device name</i> - name of serial USB device provided by OS to programmer (/tty/USBx, COMx).</li>
  <li><i>Skip bad blocks</i> - skip read/write/erase of bad blocks. Bad blocks are read once for chip before read/write/erase operation.
  Bad block is considered bad if a specific page spare area byte contains non-0xFF value.</li>
  <li><i>Include spare area</i> - read/write page spare area along with main area.</li>
</ul>

<a name="programmer_operations"/>
<h1>Programmer operations</h1>
<ul>
  <li><i>Read ID</i> - read chip ID including manufacture, device and other information.</li>
  <li><i>Erase</i> - full chip erase.</li>
  <li><i>Read</i> - full chip read.</li>
  <li><i>Write</i> - write of buffer to chip.</li>
  <li><i>Read bad blocks</i> - read all bad blocks.</li>
</ul>