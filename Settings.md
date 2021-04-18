<h1>Programmer settings</h1>
<ul>
  <li><i>USB device name</i> - name of serial USB device provided by OS to programmer (/tty/USBx, COMx).</li>
  <li><i>Skip bad blocks</i> - skip read/write/erase of bad blocks. Bad blocks are read once for chip before read/write/erase operation.
  Bad block is considered bad if a specific page spare area byte contains non-0xFF value.</li>
  <li><i>Include spare area</i> - read/write page spare area along with main area.</li>
</ul>