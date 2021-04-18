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