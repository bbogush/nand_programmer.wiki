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