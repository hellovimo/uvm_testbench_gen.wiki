## Table of Contents
- [1. Lets Deep Dive and See The Detailed Operation Of UVM Template Generator As Given Below](#1-Lets-Deep-Dive-and-See-The-Detailed-Operation-Of-UVM-Template-Generator-As-Given-Below)
- [2. Creating Single UVM Component/Object](#2-Creating-Single-UVM-ComponentObject)
- [3. Interface File Generation](#3-Interface-File-Generation)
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

  <img src="https://github.com/hellovimo/uvm_testbench_gen/blob/main/Snapshots/6_uvmtbg_sc_agentcode1.JPG"/>
  <img src="https://github.com/hellovimo/uvm_testbench_gen/blob/main/Snapshots/6_uvmtbg_sc_agentcode2.JPG"/>
  <img src="https://github.com/hellovimo/uvm_testbench_gen/blob/main/Snapshots/6_uvmtbg_sc_agentcode3.JPG"/>

## 3. Interface File Generation

* Interface are created specifically to encapsulate the communication between blocks, allowing a smooth refinement from abstract system-level through successive steps down to lower RTL and structural levels of the design and also helps in binding the static world with the dynamic testbench world.
* The tool provides user with 3 ways of creating the interface as shown below in the snapshot, namely "Default interface, User Defined Interface and Load Interface from spreadsheet".

  <img src="https://github.com/hellovimo/uvm_testbench_gen/blob/main/Snapshots/7_uvmtbg_sc_intf1.JPG" />

* Default interface are just dummy interface template where the user has to write/fill in all the required interface information not through the tool. Snapshot of the dummy interface is shown below.

  <img src="https://github.com/hellovimo/uvm_testbench_gen/blob/main/Snapshots/7_uvmtbg_sc_intf2.JPG" />

* Now lets see the working operation of "User Defined Interface". The moment user clicks the drop-down option and chooses the "User Defined Interface", the tool automatically pops-up the entry frame for user to fill up the interface definition details and the entry widget is self explanatory as shown below.

  <img src="https://github.com/hellovimo/uvm_testbench_gen/blob/main/Snapshots/7_uvmtbg_sc_intf3.JPG"/>

* Below is an example of the fill-ed in details for a signal inside the frame entry widget. Once the user enters the details about a signal and if he wanted to add more signals onto the interface, the user just need to click the "NEXT INTERFACE CONFIG" button and by doing so the tool adds up a new entry widget row for the user to enter more signals/details. Below snapshot shows the examples.

  <img src="https://github.com/hellovimo/uvm_testbench_gen/blob/main/Snapshots/7_uvmtbg_sc_intf4.JPG" />

* Below snapshot shows an example of filled in details for the interface.

  <img src="https://github.com/hellovimo/uvm_testbench_gen/blob/main/Snapshots/7_uvmtbg_sc_intf5.JPG" />
  <img src="https://github.com/hellovimo/uvm_testbench_gen/blob/main/Snapshots/7_uvmtbg_sc_intf5a.JPG" />

* Once when the user knows that he has entered all the required signal information's all he needs to do is click "DONE INTERFACE CONFIG" to let the tool know you have finished entering all the required details. When the user clicks done interface, the tool interface captures all the user defined interface signals names into their respective hash arrays and use it during the generation stage.  Below is the snapshot of the tool after the user clicked the done interface config and before generating the interface. All the user needs to do now is click the "GENERATE CODE" to produce the interface output.

  <img src="https://github.com/hellovimo/uvm_testbench_gen/blob/main/Snapshots/7_uvmtbg_sc_intf6.JPG" />

* Below snap-shot shows the code snippet for the user defined interface that we created with required details described below.

  <img src="https://github.com/hellovimo/uvm_testbench_gen/blob/main/Snapshots/7_uvmtbg_sc_intf7.JPG" />

* Now lets see the working operation of "Load Interface". In this mode the user can define the required interface definition in the spread-sheet and load it into the tool to generate the required interface output. He can also modify and regenerate the required interface. The moment user clicks the drop-down option and chooses the "Load Interface", the tool automatically pops-up drop-down option to choose the required spread-sheet to be loaded.

  <img src="https://github.com/hellovimo/uvm_testbench_gen/blob/main/Snapshots/7_uvmtbg_sc_intf8.JPG" />

* The moment when the user clicks the right click, the tool pops-up the file browser window as shown below. So the user can choose the required spread-sheet which contains the interface details and press "DONE INTERFACE CONFIG" to indicate to the tool that interface definition is provided by load interface and proceed to generate the output.

  <img src="https://github.com/hellovimo/uvm_testbench_gen/blob/main/Snapshots/7_uvmtbg_sc_intf9.JPG" />

* Below is the format snapshot of the spread-sheet which the tool utilizes and so does provided to the user to enter the interface definition. 

  <img src="https://github.com/hellovimo/uvm_testbench_gen/blob/main/Snapshots/7_uvmtbg_sc_intf10.JPG" />

* For more usability, not only the tool takes only the interface information provided in the Sheet1, but the user can maintain the same spread sheet to have details about multiple interfaces in different sheet. All the user has to do is, choose the required spread-sheet file from the file dialog window and enter the sheet name which the user wanted to use to generate the required interface. Please see the below snapshot for example.
Format : <Spread Sheet Path>, <Sheet name> . Eg : Uvm_Template_Generator_Interface_Declaration_Sample_2.xlsx, Sheet2

  <img src="https://github.com/hellovimo/uvm_testbench_gen/blob/main/Snapshots/7_uvmtbg_sc_intf11.JPG" />

* Reference/Example spreadsheet is kept in the below path. You can copy over to your local area for further testing.
  >[Interface Definition Spread Sheet](https://github.com/hellovimo/uvm_testbench_gen/blob/main/Uvm_Template_Generator_Interface_Declaration_Sample.xlsx)

* Below is the snapshot of the interface file created using the 3rd option which is by loading the interface defined in the spread-sheet.

  <img src="https://github.com/hellovimo/uvm_testbench_gen/blob/main/Snapshots/7_uvmtbg_sc_intf12.JPG" />