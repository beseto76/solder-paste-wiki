
The precision of component placement
Once done completely by hand
Was followed by simple automation
These electronic components came in standard packages with leads that fit through holes in the circuit board
little accuracy was required when inserting these components since the leads were spaced at
two-and-a-half millimeters or 100 mils in
Comparison today's ultrafine pitched surface mount components
Can have leads spaced at a little over a third of a millimeter or 15 mils?
The challenge in surface mount technology is to accurately and repeatedly
Place these components onto the solder paste covered lands of the circuit board
The closer the lead spacing or finer the pitch the greater the challenge becomes
Let's start by reviewing the basic process steps in surface mount assembly
First solder paste is printed on to the lands of a circuit board using a stencil and squeegee
Next the components are automatically placed on the board so that the leads or terminations are
Accurately aligned to the solder paste covered lands
Finally the heat from the reflow oven
Activates the flux in the solder paste and melts the pace to join the lands and component leads
This program will examine the details of the surface mount components
Also referred to as pick in place
You will be introduced to pick-and-place machines and component packaging
Then we'll examine the proper setup and operation of some typical placement machines
Last we'll discuss troubleshooting procedures along with some recommendations for preventive maintenance
Component placement machines can be large and complex
They can easily intimidate a new operator
it's important to become familiar and comfortable with exactly how the Machine operates I
Remember the first time I saw this machine I was totally overwhelmed
I never thought I'd be able to set up and operate something this complicated but practice makes perfect
Some placement machines are semi-automatic
This means that certain adjustments need to be done manually
Most are fully automatic
Some pick-and-place machines move the table that holds a circuit board during placement
While others utilize a stationary table with a head that moves to the correct location on the board to place the component
The surface mount components that need to be placed come packaged from the manufacturer in three different ways on
tape and reel in
tubes or sticks and in waffle or matrix trays
The most common method is tape and reel
Smaller components usually chip resistors and capacitors are supplied in perforated tape that is wound on a real
The reel is loaded onto a feeder. Then the tape is threaded onto a take-up reel
Theatres are placed in pre-selected locations on the placement machines as
Parts are needed. The tape is advanced and the components are picked up and placed in their proper locations on the circuit board
Some manufacturers supply components in tubes
These parts are usually small to medium sized gullwing and JE lead components
The tubes may be stacked loaded on top of the theatres in
Other systems the components are emptied from the tubes into the feeders
The sequence in which these components are picked up and placed is determined by the program
Larger components such as qfps and PLC CS are usually supplied in matrix trays a
Smaller version of a matrix tray is called a waffle pack
These trays are loaded onto the machine
Be careful with components that have thin flexible leads to avoid skewing or bending
The components are accessed when required by the program
Now that you've seen the typical ways in which components are fed
Let's take a look at how they are picked up and placed on the board
For high speed high-volume placement of devices on tape and reel there are systems with rotating turrets
These turrets have many nozzles for placing the components. This is done with machine gun rapidity
For the larger devices a system of single or dual placement heads is used
These heads can access nozzles of different sizes to pick up and place the components
The other features of placement machines consist of rails that transfer the circuit boards into and out of the machine
The table that keeps the board stationary using vacuum or clamping
The pins or fixtures used to support the board on the table
The vision system used to verify correct board orientation and to verify the component being placed and
The computer program which contains a description of the board to be assembled
The program also specifies the components required their location on the board in XY coordinates
Their orientation and the sequences in which they'll be placed
Now that you've been introduced to the basics of component placement machines
Let's examine what's required to set them up in order to place components onto a circuit board
Every circuit board your company assembles has its own computer program
This program contains what we call the board description
the description consists of the circuit board type and size a
Catalog of the quantity and descriptions of the components required
The feeder locations for these components the components location and orientation on the board
The sequence in which the components will be placed and the alignment reference or fiducial markings on the board
These fiducial marks are checked with an optical camera. So that components can be placed accurately
The program may be loaded directly into a particular placement machine
Or may be loaded from a main computer into all the pick-and-place machines within a particular surface mount assembly line
Your company may have one surface mount line or several different lines that assemble different products
Each line may contain one or more placement machines
a
Common high-speed configuration is to have a fast pick-and-place machine
Dedicated to placing the smaller components from tape and reel and a slower machine
Dedicated to placing larger components from tubes or trays
Some machines have the capability to do both
Let's assume you've already loaded the program for a new product to be assembled
the first step is to verify that the circuit boards on hand have the same part number and revision number as
specified in the documentation and program
Now let's look at how the components are loaded onto the machine
as we mentioned earlier
Components come from the manufacturer and tape and reel in tubes and in matrix trays or waffle packs
Your documentation will list all the components required for the job
It will also indicate the correct feeder location that each component goes into
Let's begin with tape and reel
many companies have dedicated feeder locations for the common chip resistors and capacitors that are used again and again,
regardless of the specific product being run
Other feeder locations may have to be changed over for each new product
Now we'll take a look at a typical method of loading the reel of components onto a feeder and
Then connecting the feeder to the machine
First snap, the feeder in place on the feeder setup base also called the feeder jig
The feeder needs to be the right size for the particular reel of components to be loaded
Eight twelve and sixteen millimeter are the most common tape widths
These widths are usually marked on the feeder if you don't have a feeder jig set the feeder on a flat surface
Now place the reel onto the feeder and thread the tape through the feeder
Then align the tape holes with the wheel sprocket now move the leader through the tape guides to the take-up reel
The leader is then threaded on to the take-up reel using the cover tape
finally cut off any excess tape
The loaded feeder is ready to be placed in the feeder location specified for that reel of components
Once you verified the correct feeder location slide the feeder in place and secure it
Now let's watch the loading of a different feeder system
Always refer to your specific theater and machine documentation for proper procedure
I
Remember feeling, like I was all thumbs when I first tried loading a feeder
but like everything else the more you do it the better you get
There is one adjustment to the feeder that may be required based on the size of the component in
Some systems this adjustment is called feeder step and in others feeder advanced
It refers to how much a component is moved before it is in the proper position for pickup
If the feeder advance is set incorrectly the part can't be picked up
The component on the tape reel either won't move far enough or may move too far
To set the feeder advance verify the tape size for that particular tape reel
loosen the feeder advance mechanism
Then move this set pin to the corresponding number on the feeder
Finally tighten the feeder advance mechanism for the new setting in
This manner the component will advance the correct distance allowing it to be picked up by the nozzle
This method of loading tape and reel components into feeders
Loading the feeders and the specified locations on the placement machines
Verifying correct advance and checking polarity and orientation when required
Continues until all the tape and reel components required for the job are loaded
It's critical to have the proper components in the correct feeder locations
Some companies have two operators working together where one Operator loads the feeders and the other verifies the part numbers of the components
Some companies have placement machines with barcode readers where the computer verifies that the correct components have been loaded into the feeder
locations
These are commonly referred to as smart feeders
Once the tape and reel components have been loaded into the pick-and-place machines the components that are in tubes can then be set up
Depending on the system. These tubes may be stacked loaded on top of the feeders or emptied directly into the feeders
Components and tubes must be checked for correct polarity as well as correct part number before loading into the machine
Some components will contain a notch or some other type of marking to indicate polarity
and your documentation will show how that marking needs to be oriented if
The components are loaded with the incorrect polarity or orientation. They will be placed incorrectly on the board and
The assembly won't perform its electrical functions properly in
Some cases the assembly can be damaged or even scrapped
The last components loaded into the placement machines are the larger components packaged in matrix trays
These components also need to be checked for polarity
It's important to verify that the correct trays are placed in the correct tray locations on the machine
Matrix trays are stacked so that empty trays can index down and be replaced by full ones
They can also be loaded one at a time then replenished by the operator when empty
So far we've loaded the computer program containing the board description for the job and have setup all the components
There are still a few other setup operations to consider
The conveyor rails need to be adjusted for the width and thickness of the circuit board
Rails are used to advance the boards from one machine to the next and to the correct position beneath the placement heads
Some systems do this automatically and
Some require that you make this adjustment manually by increasing or decreasing the space between the rails to accommodate the board
You may also have to check to see that proper supports are available
Depending on the size of the circuit board to be assembled
The more familiar you become with a particular placement machine the more awareness you'll have about how much support different boards need
It's also important to check that the proper size pickup nozzles are on the turrets or placement heads
Nozzle sizes will also be specified in your documentation
Some machines that place the larger components have a system of nozzle holders in which different sized nozzles are kept
During the placement operation the pickup head will automatically go and get the right sized nozzle for the particular part to be placed
Once the machines are properly set up the pick-and-place operation can begin
The board's that are printed with solder paste can either be fed on a conveyor or may be loaded manually by the operator
During the loading process it's critical to handle the board's only by the edges. So the solder paste isn't smeared
here's what happens during the pick-and-place operation as
The board moves into the placement machine
The vision system will verify proper alignment and positioning from the fiducial markings on the board
Then the nozzles sequentially pick up and place the components an
Infrared beam activates a camera that takes a picture of the component being placed
That picture is compared to the component description stored in the computer
the computer also verifies that the leads are not splayed or bent and
That the device is being placed in the correct location on the board
Now let's take a look at exactly how the device is on tape and reel are picked up and placed
Notice how the tourist rotates around to the theater a
Type of switch called a solenoid activates the feeder which in turn advances the tape containing the component
The nozzle then picks up the component
Orient's it correctly and places it on the board
It happens really fast, doesn't it?
Let's watch it in slow motion so you can see it more clearly
Here's the way another system does the same thing
Now let's take a look at the operation of tube feeders a
Head containing the right sized nozzle then picks up the device and places it on the board in the correct location
For matrix tray or waffle pack operation the components are picked up directly from the trays and placed in their designated
locations on the board
After the first board is completely assembled it is important to perform a complete visual inspection
We need to make sure that the correct components have been used that the polarity or orientation is correct
And if the placement is accurate
Some placement machines include an automatic vision inspection system
This system will ensure that all of the components have been placed accurately and correctly
Your company will have a standard operating procedure defining how many boards need to be thoroughly inspected before production can begin
During production
The machines will continue placing components until a particular component is used up at that point
The machine will stop and sound an alarm
When reels need to be changed we repeat the same procedure used to set up the reels
Follow similar procedures when either the tube feeders or trays need replenishing
some systems require input on the number of components in the trays and
Don't forget to verify polarity and orientation
The last portion of this video deals with types of problems that can occur with placement machines
possible solutions and tips for preventive maintenance
It's interesting how scared you get when you're doing something new and you think there could be a problem
Now that I've worked here for a while if something does go wrong. I try to track it down if I can't figure it
I call one of the maintenance techs in
an ideal world
Component placement is a fully automated operation that works perfectly all the time
All you have to do is replenish the components as they run out
But even with experienced operators the biggest source of errors comes from loading the feeders incorrectly
This isn't an ideal world and machines aren't perfect
That's why it's important to always be alert and on the lookout for potential difficulties, so that a problem can be detected early
If several boards are assembled incorrectly
They will have to be scrapped or undergo costly rework operations. Both of which can affect the economic well-being of your company
Here are some of the types of placement machine problems that may occur along with some recommended actions to take
If the feeder is not feeding parts correctly the sensor will stop the machine
First check that the tape is threaded properly
If the tape is threaded properly verify that the feeder advancement setting is correct
If a reel is loaded in an incorrect feeder location the component may not be picked up
Check your documentation and load the reel in the correct feeder location ask another operator to verify the corrected setup
If a circuit board has been loaded in the wrong orientation
The fiducials won't be readable and the machine will stop
Make sure the board is oriented as specified in your documentation
The machine will also stop when there is a tape. Jam
Remove excess tape from the jam feeder making sure the tape is still threaded properly
In correct components and polarity orientation are other problems that usually occur with tube feeders
waffle packs and matrix trays
Again, these types of errors must be rectified
Gullwing leads can have Co planarity problems or may be skewed and won't be centered exactly on the land
Some vision systems will catch a non-planar component or skewing problem and stop the machine before placement
Sometimes a component may end up a little shifted from its correct position
this may also be detected by a vision system a
Thorough visual inspection would also identify this problem
Tweezers can be used to gently move the part into the correct position
Sometimes all of the components may be placed inaccurately because of poor or unreadable fiducials on the board on
Some older machines sloppy placement can be caused by old belts and worn parts and the lack of an adequate
preventive maintenance program a
Stopgap solution to this problem is to program offsets to compensate for the sloppy placement
You may learn the skills to do this or it may be done by a technician or engineer
Other factors that can contribute to inaccurate placement include rails out of alignment
turret nozzles out of alignment an
Improperly operating vision camera or simply poor quality circuit boards
What's really important is that you are able to catch these problems early so that there aren't a large number of missus imbel boards
Which means lots of rework or scrap?
The sooner the problem can be detected and resolved the sooner the surface mount line will be back in operation making good assemblies
If something happens that you don't understand always ask a question. It's always better to ask than ignore
Preventive maintenance is also a factor in keeping placement machines running properly
Here are some steps to follow at least once a day usually at the end of your shift
Vacuum the inside of the machine for fallen components if these devices are allowed to accumulate
They can get into moving parts and cause damage to the machine
Cut off excess use tape from feeders to prevent jamming
The placement machines should be wiped down with a lint-free cloth
Dust can be a big problem for these machines. It usually comes from the paper tape that holds the components
maintaining a clean environment prevents premature wear
it's also a good idea to periodically grease the table rods and bearings and to check any belts for wear and
Replace them when necessary
Refer to your machine documentation for specific preventive maintenance schedules and procedures
This program has examined the fundamentals of the surface mount component
You were introduced to pick-and-place machines and the three different methods of packaging surface mount components
Then we saw what was required to set up the machines for operation and how the placement operation occurred
Finally you were provided with some troubleshooting and preventive maintenance procedures
It's important that you understand how these placement machines operate and to be alert to potential problems
You'll be able to take pride in your work and to do the best job possible
Remember a single error can result in costly rework and even ruin an entire assembly
Your performance can make the difference in the continued success of your company
You