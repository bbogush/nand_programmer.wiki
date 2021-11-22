Welcome to the nand_programmer wiki!

<h1>Table of contents</h1>

<ol>
  <li><a href="#faq">FAQ</a></li>
  <li><a href="#issues_and_limitations">Issues and limitations</a></li>
  <li><a href="PCB">PCB</a></li>
  <li><a href="Components">Board components</a></li>
  <li><a href="Soldering">Soldering</a></li>
  <li><a href="BurnFirmware">Burn firmware</a></li>
  <li><a href="AddNANDChip">Add new parallel NAND chip</a></li>
  <li><a href="AddSPIChip">Add new SPI chip</a></li>
  <li><a href="NANDChipConnection">Parallel NAND chip connection</a></li>
  <li><a href="SPIChipConnection">SPI chip connection</a></li>
  <li><a href="Settings">Programmer settings</a></li>
  <li><a href="Operations">Programmer operations</a></li>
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

<a name="issues_and_limitations"/>
<h1>Issues and Limitations</h1>
<ul>
  <li>Low flash write speed on Windows 10. Probably issue with driver.</li>
  <li>No support of ECC calculation. In order to recover some device firmware the dump with spare area is required.</li>
</ul>