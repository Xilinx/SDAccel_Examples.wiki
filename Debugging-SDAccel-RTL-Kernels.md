Debugging SDAccel RTL Kernels 
======================

The Xilinx SDAccel FPGA platforms supports Xilinx Virtual Cable(XVC) protocol capability, by emulating JTAG over PCIe.

To take advantage of this capability, SDAccel enables running the XVC Server. The XVC Server is an implementation of Xilinx Virtual Cable (XVC) protocol, which allows (local or remote) Vivado to connect to a target FPGA for debug leveraging standard Xilinx standard debug cores like Integrated Logic Analyzer - ILA, Virtual Input/Output - VIO, and others.

Traditionally, a physical JTAG connection is used to debug FPGAs. SDx platforms have leveraged Xilinx XVC, for a debug flow that enables debug in the cloud.

There are two main design modifications which enable XVC debug:

## **Instantiating Debug cores in the RTL Kernel**

You need to instantiate debug cores like Integrated Logic Analyzer - ILA, Virtual Input/Output - VIO, and others in your application RTL kernel code.
Below is an example of an ILA Debug core is instantiated in the RTL Kernel source file of the [RTL Kernel Debug example design](https://github.com/Xilinx/SDAccel_Examples/tree/next/getting_started/rtl_kernel/rtl_vadd_hw_debug) on Git.

	src/hdl/krnl_vadd_rtl_int.sv
The ILA monitors the output of the combinatorial adder.

		// ILA monitoring combinatorial adder
		ila_0 i_ila_0 (
			.clk(ap_clk),              // input wire        clk
			.probe0(areset),           // input wire [0:0]  probe0  
			.probe1(rd_fifo_tvalid_n), // input wire [0:0]  probe1 
			.probe2(rd_fifo_tready),   // input wire [0:0]  probe2 
			.probe3(rd_fifo_tdata),    // input wire [63:0] probe3 
			.probe4(adder_tvalid),     // input wire [0:0]  probe4 
			.probe5(adder_tready_n),   // input wire [0:0]  probe5 
			.probe6(adder_tdata)       // input wire [31:0] probe6
		);

## **Host Code Changes to support debugging**

The application host code can also be modified to ensure that the customer can set up the ILA trigger conditions after the application has been programmed into the device, but prior to actually running the kernel. 

	 
		....
		```c_cpp		
		cl::Program::Binaries bins = xcl::import_binary_file(binaryFile);
		devices.resize(1);
		cl::Program program(context, devices, bins);
		cl::Kernel krnl_vadd(program,"krnl_vadd_rtl");
		
		wait_for_enter("\nPress ENTER to continue after setting up ILA trigger...");
		
		//Allocate Buffer in Global Memory
		....
		
		//Launch the Kernel
		q.enqueueTask(krnl_vadd);



## **Starting Debug Servers**

**Starting Debug Servers on Amazon F1 instance**
Instructions to start the debug servers on an Amazon F1 instance can be found here: [https://github.com/aws/aws-fpga/blob/master/hdk/docs/Virtual_JTAG_XVC.md](https://github.com/aws/aws-fpga/blob/master/hdk/docs/Virtual_JTAG_XVC.md)

**Starting Debug Servers on Nimbix and other cloud platforms**
There are 2 steps required start the debug servers prior to debugging the design in Vivado Hardware Manager.

Goto the Vivado installation 

Step 1: Run the xvc_pcie driver
	
	>$(VIVADO_INSTALL)/xvc_pcie -d /dev/xclmgmt0 

Step 2: Start the XVC server on port 10200 and the hw_server on port 3121

	>$hw_server "set auto-open-servers xilinx-xvc:localhost:10200" -e "set always-open-jtag 1" 



## **Debugging design Using Vivado Hardware Manager**

Vivado Hardware Manager (Vivado or Vivado Lab Edition) can be running on the target instance (i.e. the cloud itself) or it can be running remotely on a different host. The TCP port on which the XVC Server is listening must be accessible to the host running Vivado Hardware Manager.

To connect the Vivado Hardware Manager to XVC server on the target, the following steps should be followed on the machine hosting Vivado:

1. Launch Vivado Lab Edition (or full featured Vivado) 
![](./assets/open_hw_manager.png)

2. Select “Open Hardware Manager”. 	

3. Connect to the target board 
![](./assets/open_new_hardware_target.png)
          
4. Connect to the target instance Virtual JTAG XVC server 	
![](./assets/add_xvc.png)

5. Select the debug bridge instance from the Vivado Hardware panel

6. In the Hardware Device Properties window select the appropriate “Probes file” for your design by clicking the icon next to the “Probes file” entry, selecting the file, and clicking “OK”. This will refresh the hardware device and it should now show the debug cores present in your design. Note the Probes file is written out during the design implementation, and is typically has the extension ".ltx". For [RTL Kernel Debug example design](https://github.com/Xilinx/SDAccel_Examples/tree/master/getting_started/rtl_kernel/rtl_vadd_hw_debug) the debug_probes.ltx file is written to the xclbin directory.
7. Vivado Hardware Manager can now be used to debug the design

![](./assets/waveform.png)