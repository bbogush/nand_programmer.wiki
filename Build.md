<h1>Software build</h1>
<h2>Requirements</h2>
Linux x32/x64, Windows x64.
<h2>Firmware</h2>
<h3>Linux</h3>
<ul>
  <li>Go to <a href="https://drive.google.com/drive/folders/1zLtebfLW6CxaWMq0rr4EfEPmeXfGk-7n">Google Driver</a>.</li>
  <li>Press "Download All".</li>
  <li>mkdir ~/dev/</li>
  <li>cd ~/dev/</li>
  <li>mv ~/Downloads/nand_programmer*.zip ./</li>
  <li>unzip nand_programmer-*.zip</li>
  <li>cd nand_programmer/compiler/</li>
  <li>tar -xvf gcc-arm-none-eabi-4_9-2015q1-20150306-linux.tar.bz2</li>
  <li>cd ..</li>
  <li>git clone https://github.com/bbogush/nand_programmer.git</li>
  <li>cd nand_programmer/firmware</li>
  <li>make</li>
</ul>
<h3>Windows</h3>
<ul>
  <li>Go to <a href="https://drive.google.com/drive/folders/15pFG1sRmd8cxjD9x2B9aag1P6Wlx8U34">Google Driver</a>.</li>
  <li>Download and install compiler (gcc-arm-none-eabi-10-2020-q4-major-win32.exe) and make (make-3.81.exe).</li>
  <li>Add path to installed binaries (arm-none-eabi-gcc.exe, make.exe) to PATH environment variable.</li>
  <li>git clone https://github.com/bbogush/nand_programmer.git</li>
  <li>cd nand_programmer/firmware</li>
  <li>make</li>
</ul>

<h2>Host application</h2>
<h3>Linux</h3>
<ul>
  <li>sudo apt-get install libboost-all-dev mesa-common-dev libglu1-mesa-dev</li>
  <li>Install Qt5.x</li>
  <li>Open ~/dev/nand_programmer/nand_programmer/qt/qt.pro with QtCreator.</li>
  <li>Go to Projects->Build->Build Steps->Add Build Step->Make. Add "install" to "Make arguments".</li>
  <li>Build->Run qmake.</li>
  <li>Build->Build All.</li>
  <li>Build->Run.</li>
</ul>

<h3>Windows</h3>
<ul>
  <li>Install boost library (boost.zip) from <a href="https://drive.google.com/drive/u/0/folders/15pFG1sRmd8cxjD9x2B9aag1P6Wlx8U34">GoogleDriver</a> archive under C:/boost/ or compile.</li>
  <li>Install Qt5.x.</li>
  <li>Open ~/dev/nand_programmer/nand_programmer/qt/qt.pro with QtCreator.</li>
  <li>Go to Projects->Build->Build Steps->Add Build Step->Make. Add "install" to "Make arguments".</li>
  <li>Build->Run qmake.</li>
  <li>Build->Build All.</li>
  <li>Build->Run.</li>
</ul>