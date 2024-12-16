### IF WE WANT TO ADD NEW COMPONENTS(CLASSES) FOLLOW BELOW STEPS:
---
- extends from the uvm_bases class for the respective component
- factory registration
- add a new function 
- create a lower component in build_phase using `type_id::create`
- connecting different components needs to be done in the connect_phase in the previous component(connect in parent class)
- create objects like transaction classes and register to the factory and also register the properties/fields/variables of the object component to the factory
- to print the structure of tb, you need to call the `uvm_top.print_topology` in end_of_elaboration_phase

>> NOTE: for randomization of packets/tx we have to use,  `uvm_do` and `uvm_do_with` (if we have the inline constraint)
  example: 
             uvm_do(req);
               or
             uvm_do_with(req,{req.wr_rd == 1});

          here req is the tx/packets

