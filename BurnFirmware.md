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