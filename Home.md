Welcome to the stlink wiki!

Misc:
Windows pre-compiled binaries are available at http://www.emb4fun.de/archive/stlink/index.html

FAQ:
Q: Where can I get help? Is there a forum or maybe a mailing list?

A: todo

Q: How can I install stlink and flash binaries on Mac OS X ? 

A: **20140811: ** installed on Mac OS X 10.9.4 with ports method, however STlink v2 does not seem to work with libusb

[https://coderwall.com/p/oznj_q](https://coderwall.com/p/oznj_q)

`sudo port install libusb automake autoconf pkgconfig`

`aclocal --force -I /opt/local/share/aclocal`

`git clone https://github.com/texane/stlink.git stlink-utility`

`cd stlink-utility`

`./autogen.sh`

`./configure`

`make`


Then trying to flash the image with STLINK v2 :

`./st-flash write ~/Downloads/irq.bin 0x8000000`

> libusb_handle_events() timeout

> [!] send_recv

However, installation of openOCD has been successful:

`sudo port install openocd +jlink +stlink +ft2232`

`/opt/local/bin/openocd --version`

> Open On-Chip Debugger 0.7.0 (2014-08-11-22:12)

`openocd -f /opt/local/share/openocd/scripts/interface/stlink-v2.cfg -f /opt/local/share/openocd/scripts/target/stm32f1x_stlink.cfg `

> Open On-Chip Debugger 0.8.0 (2014-08-11-15:36)

> Licensed under GNU GPL v2

> For bug reports, read

> 	http://openocd.sourceforge.net/doc/doxygen/bugs.html

> Info : This adapter doesn't support configurable speed

> Info : STLINK v2 JTAG v21 API v2 SWIM v4 VID 0x0483 PID 0x3748

> Info : using stlink api v2

> Info : Target voltage: 3.244269

> Info : stm32f1x.cpu: hardware has 6 breakpoints, 4 watchpoints

and connecting to the server through telnet yields a successful installation

`telnet localhost 4444`

> Connected to localhost.

> Escape character is '^]'.

> Open On-Chip Debugger

any hints ?

