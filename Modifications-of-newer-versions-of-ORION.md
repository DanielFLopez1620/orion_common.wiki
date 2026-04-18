# Modifications of newer versions of ORION

This Wiki page is oriented for compiling some changes that can be made to version 1.3.2 in order to improve the development, construction and energy capacities of the robot. Currently, under the changes made for later versions. Currently, based on the 1.6.3.

## Index

You can find the next information:

- [Replacing the regulator LM2596](#replacing-the-regulator-lm2596)
- [Disassemble the original battery stack](#disassemble-the-original-battery-stack)
- [Assembling the 12 x 18650 battery stack](#assembling-the-12-x-18650-battery-stack)
- [Adding two caster wheels](#adding-two-caster-wheels)
- [Integrating battery energy level system](#integrating-battery-energy-level-system)
- [Integrating a mic to the system](#integrating-a-mic-to-the-system)

## Replacing the regulator LM2596

<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Note on regulator</b>
  <p>The LM2596 can be easily changed to the XH-M404 regulator as shown in the image below. Just consider that the regulator may just use the two upper holes for the screws of the regulator support.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.5.1_com/A053.jpg" width="400"/><br/>
</div>

<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Additional view</b>
  <p>Change of regulator</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.5.1_com/A061.jpg" width="400"/><br/>
</div>

Go to [Index](#index).

## Disassemble the original battery stack

Follow the next steps:

<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 01</b>
  <p>The change is required as when connecting the RPi, the voltage has a huge change and cannot maintain the nominal 11.1 V of the 18650 batteries on the configuration presented previously. So, start by taking off the regulator wall.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.5.1_com/A001.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 02</b>
  <p>Then check that all the connections aren't tangled and that you can take off the battery stack safely.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.5.1_com/A002.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 03</b>
  <p>Dismount the nuts that ensure the 3 state switch, take off the batteries wall and disconnect the charging port. Ensure that the robot is turned off.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.5.1_com/A003.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 04</b>
  <p>With the help of pliers remove the nuts and washers of the stack. Also with the help of a screw driver, disconnect the ports of the 3 state switch, be careful with the short circuits.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.5.1_com/A004.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 05</b>
  <p>Prepare you soldering iron and a copper tap to remove the thin.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.5.1_com/A005.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 06</b>
  <p>Place the battery stack as shown in the picture below and remove the insulate tape.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.5.1_com/A006.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 07</b>
  <p>By using the soldering iron and the copper tape, remove all the connections of the BMS, thsi is going to be used when building the module again.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.5.1_com/A007.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 08</b>
  <p>Do the same process with the cables. Then you can remove the screws and safe the battery holder platform for later.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.5.1_com/A008.jpg" width="400"/><br/>
</div>

Go to [Index](#index).

## Assembling the 12 x 18650 battery stack

<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 1</b>
  <p>Prepare the battery stack support, and eight spacers M3 hex standoffs (4 of 10 mm and 4 of 20 mm). If you do not have a support, you can print a footprint and cut it on cardboard, reinforcing with insulate tape.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.5.1_com/A009.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 2</b>
  <p>Mount the spacers, like shown in photo below. If the structure seems to be weak. Add flat washers to both sides of battery platform.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.5.1_com/A010.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 3</b>
  <p>Prepare four M3 x 10 mm button head screw, four washers, four nuts and two B18650 x 3 battery holder.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.5.1_com/A011.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 4</b>
  <p>Place the battery holders on the platform. Make sure they are tight.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.5.1_com/A012.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 5</b>
  <p>Prepare the BMS, glue it to the platform and weld the output cables if you haven't.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.5.1_com/A013.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 6</b>
  <p>Prepare cable that allows a curret flow of more that 5A, and also keep near your tools to weld.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.5.1_com/A014.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 7</b>
  <p>Let's start by making the GND connection on both battery stacks. For this make sure, pass the cable through the holes of the stack, weld it on both sides (preventing to use too much space on the battery side as it may not fit later) and check continuity with a DVM.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.5.1_com/A015.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 8</b>
  <p>Extend the cables and check the proper size to connect them to the 0 V place of the BMS.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.5.1_com/A016.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 9</b>
  <p>Weld, then secure continuity.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.5.1_com/A017.jpg" width="400"/><br/>
</div>

**NOTE:** Do not place the batteries while the stack is hot, as this may ignite the batteries.

<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 10</b>
  <p>Prepare more cable for the other connections.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.5.1_com/A018.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 11</b>
  <p>Weld the connections at the 4.2 V point as shown in the image below.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.5.1_com/A019.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 12</b>
  <p>Then weld the pair to the BMS module at 4.2 V too.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.5.1_com/A020.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 13</b>
  <p>After letting it to cool down, check that the voltage for the two batteries (or one placed) allows the voltage as displayed in the image below. Take the batteries out after the test.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.5.1_com/A021.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 14</b>
  <p>Prepare cable for the third connection.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.5.1_com/A022.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 15</b>
  <p>Weld the connection at 8.4 V in the battery holders.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.5.1_com/A023.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 16</b>
  <p>Weld the connection at the 8.4 V connection on the BMS.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.5.1_com/A024.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 17</b>
  <p>Review that there is no short circuit and that all the welded components will keep in place. </p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.5.1_com/A025.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 18</b>
  <p>After the weld is cold again, check the batteries at this point by inserting them. After the tests... remove them as there is more to weld.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.5.1_com/A026.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 19</b>
  <p>Prepare the fourth pair of cable of the battery stack, then weld it as done with the previous steps in the 12.6 V zone.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.5.1_com/A027.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 20</b>
  <p>Before moving on, do not forget to cut and insulate the original cables of the stack of batteries.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.5.1_com/A028.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 21</b>
  <p>Make test with all the batteries and partial arrangements to test voltage and continuity. As ORION consumes a lot of energy, if one battery or one part of the stack do not work, then the robot won't work either.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.5.1_com/A029.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 22</b>
  <p>With the help of insulate tape, organize the cables and keep them in position.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.5.1_com/A030.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 23</b>
  <p>Prepare the second floor's battery holders.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.5.1_com/A031.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 24</b>
  <p>Then prepare fragments of cable to connect the second with the first floor. You will require six cables of 4 cm and six cables 8 - 10 cm.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.5.1_com/A032.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 25</b>
  <p>Start by welding the 0V points on the battery stacks.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.5.1_com/A033.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 26</b>
  <p>Prepare more cable for the next connection that will be at 8.4 V.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.5.1_com/A034.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 27</b>
  <p>Weld them and check continuity with a DVM.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.5.1_com/A035.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 28</b>
  <p>Prepare a pair of longer cables.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.5.1_com/A036.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 29</b>
  <p>Weld the pair to the 4.2 V section of the battery holder.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.5.1_com/A037.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 30</b>
  <p>Prepare other pair of cables and weld it to the 12.6 V section on the battery holders.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.5.1_com/A038.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 31</b>
  <p>Ensure the original cables in position and insulate them.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.5.1_com/A039.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 32</b>
  <p>Prepare the battery holder platform with four M3 x 12 mm button head screw, four flat washers and four nuts.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.5.1_com/A040.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 33</b>
  <p>Add the battery stacks to the platform, and tighten the screws.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.5.1_com/A041.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 34</b>
  <p>Prepare 2 M3 x 16 Button Head Screws to help (temporal) to keep in place the stack.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.5.1_com/A042.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 35</b>
  <p>Add the two screws</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.5.1_com/A043.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 36</b>
  <p>Weld the 0V and 8.4 connections as shown in the image below, then take off the two screws.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.5.1_com/A044.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 37</b>
  <p>Then weld the other side, the reason this cables are longer is to ensure you can open the battery stack to access the down batteries.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.5.1_com/A045.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 38</b>
  <p>Now, start final test on the battery connecting the twelve 18650 batteries on the model.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.5.1_com/A046.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 39</b>
  <p>Make sure to validate each voltage point has the required value of voltage and that this applies for the group and the individual battery holders.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.5.1_com/A047.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 40</b>
  <p>After the test, proceed to insulate the connections with insulate tape.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.5.1_com/A048.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 41</b>
  <p>If you note that the space between the batteries stack is bigger than 20 mm and the spacers are too short. Add more spacers to reach the distance required.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.5.1_com/A049.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 42</b>
  <p>Approximately, the distance is between 26 mm to 36 mm. Make sure that all the battery stack isn't higher than 80 mm, otherwise it won't fit on the robot.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.5.1_com/A050.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 43</b>
  <p>Prepare six M3 x 6 mm screw and six flat washers, then place the battery stack.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.5.1_com/A051.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 44</b>
  <p>As suggested above, if you see it is unstable, be careful and add flat washers.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.5.1_com/A052.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 45</b>
  <p>Make test with the robot and ensure it is capable to power it on.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.5.1_com/A053.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 46</b>
  <p>Then place, the battery stack on the robot, ensure to add the nut and washers. Here you are done with the change, end up by placing the walls, the switch and ensuring all is in place.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.5.1_com/A054.jpg" width="400"/><br/>
</div>

Go to [Index](#index).

## Adding two caster wheels

You can now add two caster wheel as the robot may have equilibrium problems, mainly if the battery stack is not well placed. You can add them as shown in the image below.

<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 1</b>
  <p>Two caster wheel demo</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.5.1_com/A062.jpg" width="400"/><br/>
</div>

## Integrating battery energy level system

If you can acquire a Battery indicator for 18650 x 3 series batteries, you can install it as shown below:

<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 1</b>
  <p>Remove the left servo wall (including the arm).</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.5.1_com/A057.jpg" width="400"/><br/>
</div>

</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 2</b>
  <p>Add the connector to the ON position, and you can have feedback on your battery.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.5.1_com/A060.jpg" width="400"/><br/>
</div>

## Integrating a mic to the system

With the model changes of the screen you can now use a microphone on the robot, as illustrated on the next picture.

</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Note on microphone</b>
  <p>Adding microphone to the robot.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.5.1_com/A063.jpg" width="400"/><br/>
</div>

Go to [Index](#index).

 