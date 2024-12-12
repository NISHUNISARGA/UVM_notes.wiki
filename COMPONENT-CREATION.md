### IF WE WANT TO ADD NEW COMPONENTS(CLASSES) FOLLOW BELOW STEPS:
---
- extends from the uvm_bases class for the respective component
- factory registration
- add a new function 
- create a lower component in build_phase using `type_id::create`
- connecting different components needs to be done in the connect_phase in the previous component
