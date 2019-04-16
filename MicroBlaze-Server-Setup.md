The Ethernet port of the board is intricate in its design. It enables TCP/IP communication through an IC between the board and the port. Due to this, basic UDP communication was not possible or at least not simple to achieve. The easiest approach was establishing a MicroBlaze echo server and modify it for our purposes.

We were able to produce a working block design with minimal warnings. Our master XDC file had to be altered to set the Ethernet Reference clock. After we produced the block diagram, we then exported the hardware and launched the SDK. We created a new LWIP Echo Server Application project, set the BSP LWIP Ethernet speed to 100mbps and then finally tested functionality. The server now echoed back any string sent to it.

The next step was to modify the MicroBlaze server to process the received data as opposed to sending it back. We didn’t want to get to deep into IP Communication, so we avoided heavy modification of the base LWIP echo server design. We simply built on it by adding some lines of code in the echo.c file. The basic form of the echo server remained the same, but it now assigns what the client sends directly to slave register 9 (the Start/Stop/Reset register). This would allow the client to control whether the stopwatch started, stopped, reset or do nothing. Client sending “0” will do nothing, “1” will stop, “2” will start and “3” would reset.  

The server now permanently returns the stopwatch values in the form:  
b‘m2-m1-s2-s1-f4-f3-f2-f1’ 

This can then be decoded and parsed easily by the client-side Python Application. The messages must be encoded, and the right buffer sizes need to be set on both client and server, otherwise garbage data is produced. In order to read and write to the slave registers, the Xil_In() and Xil_Out() functions have to be used in the C code. 

Xil_In() would read from a specified memory address and takes one argument, the address. 

Xil_Out() would write to a specified memory address and therefore needs two inputs, the address and value. 

After finding the addresses, I simply assigned their values to integers and then attached these integer values to a string named stopwatch_val which was then attached to the payload and sent back to the client. The client must constantly send a packet in order to receive a packet, which isn’t ideal, but it was the simplest solution for our purposes. The struct “p” is a packet struct. It contains the payload, the length of the payload and some other information about the packet. It can be sent, received and modified and is a crucial component to the TCP/IP communication setup.