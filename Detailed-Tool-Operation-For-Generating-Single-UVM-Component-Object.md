## Table of Contents
- [1. Lets Deep Dive and See The Detailed Operation Of UVM Template Generator As Given Below](#1-Lets-Deep-Dive-and-See-The-Detailed-Operation-Of-UVM-Template-Generator-As-Given-Below)
- [2. Creating Single UVM Component/Object](#2-Creating-Single-UVM-ComponentObject)
##

## 1. Lets Deep Dive and See The Detailed Operation Of UVM Template Generator As Given Below

The UVM template generator provides the user to generate,
- Single UVM Components
- Complete UVM VIP as shown below
  
  <img src="https://github.com/hellovimo/uvm_testbench_gen/blob/main/Snapshots/1_uvmtg_sc_mainpage.JPG" width="500" height="150"/>

## 2. Creating Single UVM Component/Object
* If you click the “Single UVM Component” generator button, below snapshot shows the list of individual components that you can create

  <img src="https://github.com/hellovimo/uvm_testbench_gen/blob/main/Snapshots/2_uvmtbg_sc_mainview.JPG" width="600" height="400"/>

* Let’s take an example of creating an agent. All you need to do is enter the name of the name of the agent you wanted to create and click the Agent radio button.

  <img src="https://github.com/hellovimo/uvm_testbench_gen/blob/main/Snapshots/3_uvmtbg_sc_agentview.JPG" width="900" height="400"/>

* Below is the filled in state for the Agent component.
  
  <img src="https://github.com/hellovimo/uvm_testbench_gen/blob/main/Snapshots/4_uvmtbg_sc_agentfilledview.JPG" width="700" height="400"/>

* Once all the information is entered, all the user needs to do is click the "GENERATE CODE" button and then the tool will generate all the required UVM templates related to this agent component as shown below. The user can exit the tool by clicking the "EXIT CODE GENERATOR" or by clicking the other buttons to generate different templates.

  <img src="https://github.com/hellovimo/uvm_testbench_gen/blob/main/Snapshots/5_uvmtbg_sc_agentfilegen.JPG" width="600" height="300" />

* Below snapshot shows the code snippet for the agent component. Similarly the other components contains the required UVM templates.