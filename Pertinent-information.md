# PERTINENT INFORMATION
                                                      ABSTRACT 

Filament winding technology is one of the fundamental fabrication methods in composite material fields, which has a high degree of automation. It is the process in which continuous strands or filament of fibres is wound on the mandrel, which is suitable for high-pressure vessels, pipes, shaft and ducts. The present filament winding machines have existed in enterprises or factories, which are high costs, heavy, complex control system and machine structure

In recent twenty years technique development, many researchers have focused on the development and improvement of composite material structure and mechanical properties, more practically-oriented mandrel design and the influence of manufacturing progressive failure of filament wound cylindrical pressure vessels [12-14]. Some researchers have concentrated on dry winding method, winding tension experiment and some other factors, which affect filament wound composite products about mechanical properties [15-17]. Filament wound components are produced by a filament winding machine where resin-impregnated fibres pass through a pay-out eye and are wound on a rotating mandrel. The manufacture of filament wound composite products by filament winding consists of many parts, the main parts of filament winding machine are mandrel, machine structure and control system [18]. Figure 1 shows the classic manufacturing flowchart of filament wound structure. 

![one](https://github.com/G-division-2019-2020-odd/Repo-06/blob/master/1P.jpg)
the main problem in filament winding process is that filament winding machine has high cost, heavy, complex control system and machine structure. The research gap is that Arduino Uno is selected to use in the portable filament winding machine with 3 axes. The aim of this study is to design a 3-axis filament winding machine with inexpensive control system on hardware and software sections. Figure 2 clearly shows research problem statement and objectives, which also can highlight machine structure and control system contributions in filament winding technique. 
![two](https://github.com/G-division-2019-2020-odd/Repo-06/blob/master/2p.jpg)
Basically, three types of winding patterns: circumferential, helical, and polar winding. The three winding patterns diagram are shown in Figure 4. The circumferential winding is a high helical winding angle that approaches almost 90 degrees. In helical winding, mandrel rotates at a constant speed while the fibre feed carriage transverses back and forth at speed to generate the desired helical winding angle. In polar winding, fibres are wrapped from pole to pole, as the mandrel arm rotates around the longitudinal axis.  
![three](https://github.com/G-division-2019-2020-odd/Repo-06/blob/master/3p.jpg)
METHODOLOGY 

Methodology section is provided with 3-axis filament winding machine design procedure, control system and filament wound composite products, which can have some related research results [38-40]. Methodology in this research paper can be briefly divided into three phases: Phase 1: Literature review and purchase related components i. It is necessary to define problems and acquire the basic knowledge about filament winding technology, winding patterns. ii. Related components need to be purchased in this project such as 3 NEMA 17 stepper motors, Arduino Uno microcontroller, CNC shield v1 module, aluminum profile accessories etc. 
Design of portable 3-axis filament winding machine with inexpensive control system 


Phase 2: Develop a 3-axis filament winding machine on prototype draft drawing  i. It is difficult to start the preliminary design of the filament winding machine, the previous and existing filament winding machine prototype structure can be consulted from other researchers’ findings [41-43]. ii. Then main machine structure needs to define, which includes the rotation unit, the carriage unit and the control unit. Phase 3: Design hardware and software sections in control system. i. Hardware section is to design winding process with related components, which can implement machine movement condition. Wiring connection diagrams are shown in details.  ii. Software design is an essential section, which can send G-codes to hardware to control the machine movements. Universal G-Code Sender software can be successfully installed and performed.

DESIGN AND SCHEMATIC DIAGRAM 

Schematic layout of a 3-axis filament winding machine can be divided into three main units: the rotation unit, the carriage unit and the control unit. These units are essential elements to develop the 3 axes filament winding machine, which can also refer to more than 3 axes filament winding machine [25-27]. 

The Rotation Unit The rotation unit consists of a 690 mm length of the mandrel, which is held on the horizontal line by two mandrel holders, and a NEMA 17 stepper motor for y-axis rotation movement. Figure 5 illustrates the rotation unit front view. The hollow mandrel diameter is 38 mm, which is made of aluminum alloy material. It is totally adequate for stepper motor y to supply the mandrel rotation torque and speed. Inside the mandrel, an optical steel lever is designed to support the mandrel and the mandrel holders, which can fix on profile accessories. 
![four](https://github.com/G-division-2019-2020-odd/Repo-06/blob/master/4p.jpg)
The Carriage Unit Figure 6 provides the carriage unit front view and side view. The carriage unit consists of ring steering gear, composite fibres, resin bath, two guide shafts, stepper motor z and stepper motor x with belts, which transfer the velocity by carriage belt holder in carriage basement. Ring Steering gear configuration looks like a ring, which can be properly controlled by stepper motor z when x movement direction is altered. Ring 


steering gear can rotate a certain angle with the carriage moves back and forth. An optimum tension force can be applied in this process, which can be easily measured. It is necessary to generate tension force before resin bath when the composite fibres are well wetted to reduce the damage of composite fibre tow surface.  
![nj,](https://github.com/G-division-2019-2020-odd/Repo-06/blob/master/5p.jpg)  

