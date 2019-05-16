To try out this project on a Nexys 4 DDR/Nexys A7:
[If the aim is to simply load the bitstream on to the board, skip to step 5]
1. Open Vivado and load the project
2. Add the IP repo folder to your repositories 
3. Update all IPs by typing this into the TCL console: upgrade_ip [get_ips]
4. Make any modifications desired and generate a new bitstream (Export Hardware to SDK if changes are made)
5. Program the board using the hardware manager and select the bitstream found in the project
6. Launch the SDK and program the MicroBlaze softcore with the available Echo server application using USB.

NOTE: If new hardware had been exported to the SDK, be sure to regenerate BSP resources