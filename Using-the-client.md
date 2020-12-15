# Using the client for telemetry reception and forwarding

The main purpose of this application is to connect to a TNC and foward packets from it to ESTCube mission control servers.
As such you need the following to use the program properly:

1. A radio that catches those precious RF waves.
2. A TNC that decodes those RF waves into usable data.
3. A telemetry client that gets the AX.25 from a TNC and performs various operations on it.

## Using the client

Before starting the client, the correct configurations should be added to the configuration file (for example which port should the client listen for TNC connections). After starting the client, the client should start receiving packets from the TNC and relaying them to an endpoint (If relaying is turned on from the configuration). The frontend of the application can be accessed to changed the setting and view the received telemetry data.

## (Software defined) Radio setup

This is the physical piece of hardware that catches RF signals.
For basic operations any should do, however in ESTCube we have tested only [RTL2832U](https://www.rtl-sdr.com/about-rtl-sdr/) chipset based and [HackRF Ones](https://greatscottgadgets.com/hackrf/one/) software defined radios.
Get yourself one to catch RF signals live or acquire some pre recorded WAV files (To be written).

### Software defined radio frontends

For windows we suggest a piece of software called [HDSDR](http://www.hdsdr.de/index.html).
This program allows you to control your SDR that means change its frequency, bandwidth etc.
However before that you need to do some setup to enable communication between the software and hardware.
If [this](http://hdsdr.de/RTLSDR_with_HDSDR.pdf) link doesn't work, just search around on the web using keywords " ExtIO-DLL HDSDR".
The process is similar with every radio out there.

For linux we suggest you use [GQRX](https://gqrx.dk). You can set it up using the following link <https://gqrx.dk/download/install-ubuntu>. Alternatively you could just use the command line for headless usage

```bash
# Pipe data directly from your SDR to DireWolf.
# 9.1.6.2 rtl_fm https://github.com/wb2osz/direwolf/blob/master/doc/User-Guide.pdf
rtl_fm -p 62 -f 435.8M -o 4 -s 48000 | direwolf -c sdr.conf -r 48000 -B 9600 -
```

## Virtual TNCs

### Soundmodem (Windows only)

[Soundmodem](http://uz7.ho.ua/packetradio.htm) is going to go through all of the data that HDSDR sends it and decides if there's an AX.25 packet present or not.
Unfortunately it just tells you if it received a packet and that's it.
This only one of the many programs that the telemetry client can connect to.

### DireWolf (Windows and Linux)

[DireWolf](https://github.com/wb2osz/direwolf) is a software soundcard packet modem/TNC and APRS encoder/decoder.
This is a preferred alternative to soundmodem as it has extensive documentation and internal checksum correction.
Install it using the instructions from the Github repository <https://github.com/wb2osz/direwolf>

```bash
# Sample at 48kHz, look for 9600 Baud packets, the data stream source is udp at port 7355
direwolf -r 48000 -B 9600 udp:7355
```

### GNU Radio Companion (Windows and Linux)

Another option to decode AX25 is to install GNU Radio Companion and then you need to add gr-satellites module to the GNURadio Companion. (master branch = maint3.8 at time of writing)

From the gr-satellites repository navigate to apps folder.
From there open up the generic_9k6_fsk_ax25.grc.
This is the module that receives an RF signals from a UDP port (GQRX output), decodes them into AX25 frames and forwards them acting as a KISS TNC over TCP/IP.
Make sure that the UDP input port matches the GQRX UDP output port!
