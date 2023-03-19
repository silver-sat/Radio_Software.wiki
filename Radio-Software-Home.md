# Welcome to the Radio_Software wiki!

We're currently using this space to learn how to best use the Github wiki features.

The Radio Software includes part of the Ground Station implementation, the remainder being provided by Avionics.  See the architecture documents on the systems pages for how the system is partitioned.


## Radio Software Requirements
[Radio Requirements Spreadsheet](https://docs.google.com/spreadsheets/d/1FAbzoUTPSk4jed_xPCMR1kgAkiJvAnprfJmEv7k3YYk/edit?usp=share_link)

### These are the ‘Level 2’ requirements from the PDR

1. Radio board shall provide an Internet connection to and from Avionics
2. Board shall provide basic status for the beacon 
3. Comms board shall tx. beacon and rx beacon info from avionics every one and a half minutes, but no more than 10.
4. Basic Requirements<br>
    4.1. The radio shall transmit a beacon using Morse code every one and a half minutes.<br>
    4.2. The radio board shall include basic status for the beacon.<br>
    4.3. The radio board shall receive beacon information from Avionics.<br>
5. Radio Link<br>
    5.1. The radio board shall receive signals from the ground<br>
    5.2. The radio shall transmit signals to the ground<br>
    5.3. The radio board shall transmit data using AX25<br>
6. The radio board shall exchange data with the rest of the CubeSat using KISS.<br>
7. Commands<br>
    7.1. The radio board shall send commands from the ground station to avionics.<br>
    7.2. The radio board shall receive commands.<br>
    7.3. The radio board shall communicate with Avionics using the KISS protocol.<br>
8. RF<br>
    8.1. The radio shall transmit at a frequency near 438 megahertz.<br>
    8.2. The radio shall receive signals at a frequency near 438 megahertz.<br>
    8.3. The radio shall transmit with an output power of no less than 30 dBm.<br>
    8.4. The radio shall transmit signals with a standard data speed of no less than 9600 baud<br>
    8.5. The radio shall receive signals with a standard data speed of no less than 9600 baud<br>
    8.6. The radio board shall exhibit a noise figure of no greater than 2 dB<br>
    8.7. The radio board shall exhibit an implementation loss of no greater than 3 dB<br>
9. Mass and Power budgets<br>
    9.1. The radio board shall have a mass of no greater than 112.8 grams<br>
    9.2. The radio board shall consume no more than 2.574 watts while transmitting<br>
    9.3. The radio board shall consume no more than 82.5 milliwatts while receiving<br>
10. Miscellaneous<br>
    10.1. Radio board shall receive data from the raspberry pi<br>
    10.2. Radio board shall receive configuration commands<br>


## Radio Software Architecture

## Repositories
| Repository | Content |
| ---------- | ------- |
|[Arduino](https://github.com/silver-sat/Radio_Software/tree/main/Arduino)|Student Arduino Code|
|[Beacon/Beacon 230121](https://github.com/silver-sat/Radio_Software/tree/main/Beacon/Beacon%20230121)| More content |
|[Packetbuffer_rateconverter](https://github.com/silver-sat/Radio_Software/tree/main/Packetbuffer_rateconverter)|
|[Radio Template/silversatradio_template](https://github.com/silver-sat/Radio_Software/tree/main/Radio%20Template/silversatradio_template)|
|[RadioTestInterface](https://github.com/silver-sat/Radio_Software/tree/main/RadioTestInterface)|
|[Variants](https://github.com/silver-sat/Radio_Software/tree/main/Variants)|
|[e2e_commands](https://github.com/silver-sat/Radio_Software/tree/main/e2e_commands)|
|[e2ecommands_metro](https://github.com/silver-sat/Radio_Software/tree/main/e2ecommands_metro)|
|[gnuradio](https://github.com/silver-sat/Radio_Software/tree/main/gnuradio)|
|[hardware/radio/samd](https://github.com/silver-sat/Radio_Software/tree/main/hardware/radio/samd)|
|[timing_experiments](https://github.com/silver-sat/Radio_Software/tree/main/timing_experiments)|
