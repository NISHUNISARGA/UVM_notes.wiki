compare to SV and V we have only $display, $strobe and $monitor for displaying but in uvm we have several display option based on the verbosity.
Default rededancy level is 200(UVM_MEDIUM).
UVM_INFO should have less than or equal to default redadency level then only the messages sent to console.
except UVM_INFO others only have 2 arguments: id and message
UVM_INFO(ID,msg,redundany_level);
ID -> is used to indicates which class is sending the data(path name of the class who is sending the data).
msg -> its a message which we wants to send to sonsole
redundancy level -> redundancy level we add to MACRO\
the advantage of using the UVM_INFO is that we can specify when to send the information to terminal/console.