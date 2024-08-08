# **CHAPTER 1**
***
## INTRODUCTION AND RUNNING UVM IN DIFFERENT TOOLS
***
### EDA PLAYGROUND
---
- select the uvm 1.2 for running the UVM code in the EDA.
- include the MACROS for the code.
- import the uvm package to code.

     
      `include "uvm_macros.svh"
      import uvm_pkg::*;
      
      module tb;
        initial begin 
           $display("HOLLA!");
           `uvm_info("TOP","HELLO = HOLLA",UVM_LOW);
        end 
      endmodule

---
### VIVADO
---
- run the vivado. once the vivado starts click on a new project and next.
- Then select the directory and give the project name and click next.
- select the rtl project type and click next.
- then in the port tab, select the choose the device which doesn't require any licence.(ARTIX-7 AC701)
- then click next and finish.
- In the project summary window, goto the target language choose the verilog(by default it will be having VHDL), then click apply and OK
- keep the simulator languages as mixed itself
- goto source window, choose the simulation source click on + button and select add or create simulation sources and click next.
- In the add sources window, we can add existing files or entire the directory or we can create a new file.
- if we are creating a new file, keep the file type as system verilog and give the name to the file and select the location, click ok and finish.
- the file will be automatically added sv file in sources, now we can add input/output ports for module if needed and click ok.
- now goto source double click on the file that just we add then the file will be open we can write our code
- save the code and now click on setting in tabbar, now select the simulation left corner.
- In simulation window, in compilation, for `"xsim.complie.xvlog.more_option"`  we have to specify `-L uvm` and click apply. then in elaboration, for `xsim.elaboration.xelab.more.option` we have to specify `-L uvm` and click apply and click ok.
- now will run the code, in the left select the simulation then click `Run simulation` and choose `Run behavioral simulation`.
- we can observe the output in the console.
***
## DIFFERENT REPORTING MACROS
***
- compare to SV and V we have only $display, $strobe and $monitor for displaying but in uvm we have several display option based on the verbosity.
- Default rededancy level is 200(UVM_MEDIUM).
- UVM_INFO should have less than or equal to default redadency level then only the messages sent to console.
- except UVM_INFO others only have 2 arguments: `id` and `message`
- UVM_INFO(ID,msg,redundany_level);
  - ID -> is used to indicates which class is sending the data(path name of the class who is sending the data).
  - msg -> its a message which we wants to send to sonsole
  - redundancy level -> redundancy level we add to MACRO\
- the advantage of using the UVM_INFO is that we can specify when to send the information to terminal/console.
