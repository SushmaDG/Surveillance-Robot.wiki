## V-Model

![-v-model diagram 1](https://cloud.githubusercontent.com/assets/22175791/20639870/9e77a12a-b3f5-11e6-8a6b-66b4dd9a05d6.png)

**Fig 41: V-Model**

<div class="page-break"></div>

## Requirement specification verification

### Mechanical design

**Dimensions**

A 3D model is built as per the design and the original dimension of each component in the design is taken into consideration to estimate the design size. This helps to validate the size and determine the deviation from the given constraint value. If the design is not satisfying the tolerance, it is altered or alternate design is selected. It is also important to consider the storage space required. This is verified by taking the dimension of each component and generating an assembly schema.

**Payload**

To test the maximum load sustained by the robot, software analysis is done in the modeling stage providing the virtual weight. Real testing is done by loading the robot and hence the load capacity is determined.

**Load**

The weight of the system is a very important constraint. The material chosen plays a vital role here. Theoretical calculations and materials guide us to choose suitable materials. But a sample material is used to estimate the weight as per the decided dimensions.

**Speed and torque**

The torque and speed of the system can be theoretically calculated and it is tested through simple hardware simulation in the component testing level.

**Cost**

The material chosen should not violate the constraint on the budget and so are the components. The total billing is verified with the estimated budget.

**Design for excellence**

The report on the design for assembly, sustainability, and manufacturability is generated and if any correction has to be made, it is done in the modeling level.


### Electronic design

**Power supply and efficiency**

The power output of each active component is determined and efficiency is calculated. Also, the operating time of the battery is noted to determine its capacity.

**Wire standards**

The wires are connected as per the standard to maintain proper connection with all the electronic modules. The connections are cross verified with the approved standard wire diagrams.


<div class="page-break"></div>

### Software

**Software compatibility**

The software and codes have to be compatible with standard software platforms and operating system and is run and check for the same.


**Quick processing**

The overall processing time consumed should be less and if it is not so, the codes are enhanced for efficiency and performance and processing time is reduced iteratively to achieve better processing time.


## Functional specification verification

**Mechanical**

The robot is made to move in all terrain as per the specification and is tested with curbs and hurdles.
It is loaded with maximum expected load and is tested for its load carrying capacity in normal and all terrain conditions.
The specified speed and torque are determined by hardware simulation.
Component arrangement can be rechecked and modified for the system betterment.


**Electronics**

The pins of processor and controllers are tested for their outputs.
The wires should be properly connected and cross verified before supplying the power.
Adequate space has to be maintained between the components for proper ventilation and this is done by following the assembly schema.
Functionality of each component is tested with integrated software to verify its output.


**Software**

The codes are executed and are verified for expected output.
Proper communication between receiving and transmitting modules are tested at lower levels before installing at final level.
The software simulation is done for all the possible conditions and also default cases have to be provided.
Emergency provisions and restoring of data is checked before final system installation.


<div class="page-break"></div>

## Internal specification verification

### Mechanical

**Bot body**

The material of the body is chosen by analyzing material graphs and is also tested by sample material to determine its load carrying capacity as per the specifications.

**Wheels**

The wheels are tested for multi terrain applications as per the requirements and other needs like ground clearance are measured and verified.

**Fasteners**

The fastened components can be manually tilted and checked to prevent the loosening and falling of the components while climbing the curbs and crossing any hurdles.


### Electronic

**Processor (Raspberry Pi 3 Model B)**

The capacity of the processor for the required application can be tested for all the conditions and its performance is validated.

**Controller (Arduino)**

The motor has to be driven properly and that is the only role of the controller.

**Encoder**

The encoder is tested with software to generate values and compared with the desired output.

**Identity sensor**

It is connected to the identity module and is verified for its range of connection.

**Range sensor**

The mapping range is verified by simple simulation and also is tested for the delay time in processing of the mapped values.

**Camera**

The performance and quality of the camera is verified by testing it in required environments.
