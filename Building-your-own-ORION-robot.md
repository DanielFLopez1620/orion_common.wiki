# Building your own ORION

<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Let me introduce you to ORION!</b>
  <p>A HRI robot for ROS2 Jazzy!</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.5.1_com/A059.jpg" width="400"/><br/>
</div>


## Index

Here you can find the collection of resources to build your own ORION robot:

- [Materials](#materials).
  - [Mandatory materials](#mandatory-materials-and-components).
  - [Optional materials](#optional-materials-and-components).
- [Costs](#costs)
- [Recommendations](#recommendations).
- [Electronics and schematics](#electronics-and-schematics).
- [Steps for construction](#steps-for-construction).
- [Results](#results).
- [Additional notes](#additional-notes).

## Materials

ORION is a flexible and modular robot, you can modify as you want. However, for usage purpose, this wiki is oriented to the original design, so before building your robot make sure you have the next materials and components collections.

### Mandatory materials and components

This includes the tools and materials to build the fourth floor ORION model. But do not forget to check optional materials to select a camera module that will be used below.

#### Screws

| **Element**                                  | **Units** |
|---------------------------------------------|-----------|
| M2.5 x 15 mm Bristol head screw             | 8         |
| M2.5 flat washer                            | 8         |
| M2.5 nut                                    | 8         |
| M3 x 5 mm Star button head screw            | 4         |
| M3 x 5 mm Bristol socket head screw         | 28        |
| M3 x 6 mm Bristol socket head screw         | 8         |
| M3 x 8 mm Bristol socket head screw         | 54        |
| M3 x 10 mm Bristol socket head screw        | 20        |
| M3 x 10 mm Bristol button head screw        | 4         |
| M3 x 12 mm Bristol socket head screw        | 20        |
| M3 x 15 mm Bristol socket head screw        | 2         |
| M3 hex standoff x 6 mm                      | 8         |
| M3 hex standoff x 10 mm                     | 22        |
| M3 hex standoff x 20 mm                     | 8         |
| M3 nut                                      | 140       |
| M3 flat washer                              | 140       |
| M3 lock washer                              | 8         |
| M4 x 6 mm Bristol socket head screw         | 6         |
| M4 x 10 mm Bristol socket head screw        | 16        |
| M4 x 12 mm Bristol socket head screw        | 18        |
| M4 x 16 mm Bristol socket head screw        | 16        |
| M4 prisoners                                | 4         |
| M4 hex standoff x 20 mm                     | 8         |
| M4 flat washer                              | 64        |
| M4 lock washer                              | 8         |
| M4 nut                                      | 60        |


#### Components

| **Element**                                 | **Units** |
|--------------------------------------------|-----------|
| Motor support for JGA371-25                 | 2         |
| Motor DC JGA371-25 100/1000 rpm             | 2         |
| Hex coupling                                | 2         |
| Wheel for hex coupling                      | 2         |
| Caster wheel 1 "                            | 1         |
| L298N motor driver                          | 1         |
| 3 state switch 15 A                         | 1         |
| 18650 batteries (6000 mAh)                  | 6         |
| BMS 18650 batteries 20 A                    | 1         |
| Battery stack 18650 x 3                     | 2         |
| Duplex cable (meter)                        | 2         |
| UTP Cable (meter)                           | 2         |
| Female-male jumpers 15 cm                   | 40        |
| Male-male jumpers 15 cm                     | 15        |
| LD19 LIDAR                                  | 1         |
| LD19 Serial device                          | 1         |
| LD19 cable                                  | 1         |
| USB Cable to Micro USB 30 cm                | 1         |
| ESP32 Doit Dev Kit 30 pins                  | 2         |
| ESP32 Terminal Adapter 30 pins              | 2         |
| USB-C cable 30 cm                           | 1         |
| Servo MG996r                                | 2         |
| Digital touch sensor                        | 4         |
| RPi 4 or RPi 5                              | 1         |
| Micro SD 64 GB                              | 1         |
| Heat sinks for RPi                          | 1         |
| USB Hub 4 outputs                           | 1         |
| USB - C cable 10 cm                         | 1         |
| ILI9225 Screen                              | 1         |
| Female Jack connector                       | 1         |
| Charger/source to Jack 12 V 5 A             | 1         |
| XH-M404 Voltage Regulator Module            | 1         |


#### Manufactured elements

| **Element**                   | **Units** | **Process**            |
|------------------------------|-----------|-------------------------|
| Complete plates              | 4         | 3D Print / Laser cut   |
| Half plate                   | 1         | 3D Print / Laser cut   |
| Servo wall                   | 2         | 3D Print / Laser cut   |
| F LIDAR wall                 | 2         | 3D Print / Laser cut   |
| L LIDAR wall                 | 2         | 3D Print / Laser cut   |
| Regulator wall               | 1         | 3D Print / Laser cut   |
| Batteries wall               | 1         | 3D Print / Laser cut   |
| Curve wall                   | 2         | 3D Print / Laser cut   |
| Speaker back wall            | 1         | 3D Print / Laser cut   |
| Screen wall                  | 2         | 3D Print / Laser cut   |
| RPi wall                     | 1         | 3D Print / Laser cut   |
| Screen Support Half 1        | 1         | 3D Print               |
| Screen Support Half 2        | 1         | 3D Print               |
| Regulator Support            | 1         | 3D Print               |
| Simple arm                   | 2         | 3D Print               |
| Custom spacer 10 x 80        | 16        | 3D Print               |
| Servo connection             | 2         | 3D Print               |
| Touch sensor support         | 4         | 3D Print               |


#### Tools

- Bristol kit.
- Bristol single wrenches.
- Pliers.
- Hammer.
- Thin pliers.
- Soldering iron.
- Soldering iron support.
- Tin (with flux).
- Wire stripping.
- Multi-meter or DVM.
- Insulate tape.
- Scissors.
- Black marker.
- Screwdriver kit.
- 3D printer (optional as you can pay in a workshop).
- Lasser cutter (optional as you can pay in a workshop).


### Optional components and materials

#### OS30A camera selection

If you choose to use the OS30A RGBD Camera, you will also need to prepare:

| **Element**                         | **Units** | **Process**            |
|------------------------------------|-----------|-------------------------|
| M3 x 12 mm Bristol Socket Head Screw | 2         |                         |
| M3 x 8 mm Bristol Socket Head Screw  | 2         |                         |
| M3 flat washer                      | 2         |                         |
| M3 nut                              | 2         |                         |
| OS30A custom support                | 1         | 3D Print               |
| OS30A camera (with cable)           | 1         |                         |

#### ASTRA S camera selection

If you choose to use the ASTRA S RGBD Camera, you will also need to prepare:

| **Element**             | **Units** | **Comment**            |
|------------------------|-----------|-------------------------|
| 1/4" screw x 1/2"      | 1         |                         |
| ASTRA S camera         | 1         |                         |


#### G Mov module and A010

If you prefer to use multiple camera devices, one depth camera (Maixsense A010) and one standard camera (RPi Camera), you can include the next elements:

| **Element**                         | **Units** | **Comment**            |
|------------------------------------|-----------|-------------------------|
| [G-Mov Module](https://github.com/DanielFLopez1620/G-Mov_Project/tree/main)                        | 1         | Check link to build it  |
| Maixsense A010                      | 1         |                         |
| Maixsense custom support           | 1         | 3D Print              |
| M3 x 12 mm Bristol Socket Head Screw | 2         |                         |
| M3 x 8 mm Bristol Socket Head Screw  | 2         |                         |
| M3 flat washer                      | 4         |                         |
| M3 nut                              | 4         |                         |
| Female-male jumper 15 cm           | 4         |                         |
| Male-male jumper 15 cm             | 4         |                         |

#### Notes on RPi usage

Keep in mind the next when working with the Raspberry Pis

In case you are working with the RPi4, it is recommended to use the a small double speaker (for stereo) with jack. This implies to change the curve wall to the curve wall that contains the sound holes on it, also the back wall won't can be a default wall.

In case you are working with the RPi5, it doesn't have a jack port, so you need a small speaker. This causes to use the simple curve wall and add the speaker wall to the back of the robot.

Both recommendations are present in the tables of cost below.

Go to [Index](#index)

## Costs
Here you can find tables related to the component and element costs, and recommended links to buy them on Amazon.

DISCLAIMER: All the prices are in USD as the 19th May 2025. Also, neither of the product presented below were sponsored, they were selected for price and design considerations during the process of the prototypes.

### Required elements

| Name                                     | Unitary value | Quantity | Subtotal   | Link         |
|------------------------------------------|---------------|----------|------------|--------------|
| DC Motor encoder/reductor 130 rpm (Kit)  |     17.39     |     2    |  34.78     | [Amazon](https://www.amazon.com/Encoder-Magnetic-Gearbox-Bracket-Reduction/dp/B07X7M1LLQ?ref_=ast_sto_dp)                                                |
| Caster wheel 1"                          |      1.25     |     2    |    2.5     | [Amazon](https://www.amazon.com/ZXHAO-Swivel-Caster-Rectangle-Bearing/dp/B07GLPJJ7D/ref=sr_1_3?sr=8-3)                                                |
| L298N Motor DC Dual H Bridge Driver Con. |      2.25     |     1    |    2.25    | [Amazon](https://www.amazon.com/BOJACK-H-Bridge-Controller-Intelligent-Mega2560/dp/B0C5JCF5RS/ref=sr_1_1_sspa?sr=8-1-spons&sp_csd=d2lkZ2V0TmFtZT1zcF9hdGY&psc=1)   |
| 3 Position Swtich 12VDC/15A              |      3.00     |     1    |    3.00    | [Amazon](https://www.amazon.com/CNAODUN-Waterproof-Toggle-Position-Weatherproof/dp/B0C68MYYLW/ref=sr_1_19?sr=8-19)                                                |
| 18650 battery 3.7V 6000mAh               |      5.00     |    12    |   60.00    | Amazon doesn't ship batteries, search on your country.   |
| BMS 18650 3S 20A PCB                     |      7.52     |     1    |    7.52    | [Amazon](https://www.amazon.com/Gumps-grocery-Lithium-Battery-Protection/dp/B0813L12X4/ref=sr_1_2?sr=8-2)                                                |
| Battery holder kits (18650x3 4 units)    |      9.99     |     1    |    9.99    | [Amazon](https://www.amazon.com/DAIERTEK-18650-Battery-Holder-Total/dp/B0BG3YLCFD/ref=sr_1_2?sr=8-2)                                                |
| Duplex cable 10 ft  18 AWG               |      7.99     |     1    |    7.99    | [Amazon](https://www.amazon.com/Conductor-Electrical-Oxygen-Free-Automotive-2AWG-16-4FT/dp/B0C5T296SR/ref=sr_1_1?sr=8-1)                                                |
| 22 AWG wire 25 ft red and black          |      9.98     |     1    |    9.98    | [Amazon](https://www.amazon.com/BNTECHGO-Silicone-Flexible-Strands-Stranded/dp/B07HGT44XY/ref=sr_1_2_sspa?sr=8-2-spons&sp_csd=d2lkZ2V0TmFtZT1zcF9hdGY)                                                |
| 120 Dupont Wire (FF, FM, MM) multicolor  |      6.98     |     1    |    6.98    | [Amazon](https://www.amazon.com/Elegoo-EL-CP-004-Multicolored-Breadboard-arduino/dp/B01EV70C78/ref=sr_1_1_sspa?sr=8-1-spons&sp_csd=d2lkZ2V0TmFtZT1zcF9hdGY&psc=1)                                                |
| LD19 Lidar Sensor                        |      74.90    |     1    |   74.90    | [Amazon](https://www.amazon.com/youyeetoo-D300-Resistant-Raspberry-Tutorial/dp/B0B1QCV4XR/ref=sr_1_1_sspa?sr=8-1-spons&sp_csd=d2lkZ2V0TmFtZT1zcF9hdGY&psc=1)                                                |
| USB A to USB C cable 2ft (x2)            |       6.99    |     1    |   6.99     | [Amazon](https://www.amazon.com/Charging-etguuds-Braided-Charger-Samsung/dp/B0B8D4DS19/ref=sr_1_3?sr=8-3)                                                |
|  USB A to micro USB 1.5 ft               |       5.49    |     1    |   5.49     | [Amazon](https://www.amazon.com/Replacement-Gold-Plated-Connectors-Compatible-Handheld/dp/B0DLPCQRR9/ref=sr_1_9?sr=8-9)                                                |
|  ESP32 30 pin and terminal adapter (x3)  |     19.99     |     1    |   19.99    | [Amazon](https://www.amazon.com/DORHEA-ESP-WROOM-32-Development-Interface-Breakout/dp/B0CP5FN6N4/ref=sr_1_3?sr=8-3)                                                |
|  MG996r servo motor 180° (x2)            |      9.99     |     1    |    9.99    | [Amazon](https://www.amazon.com/AEDIKO-MG996R-Control-Digital-Helicopter/dp/B09BZ5955Z/ref=sr_1_9?sr=8-9)                                                |
|  Digital Capacitive Touch Switch         |      0.85     |     4    |     3.40   | [Amazon](https://www.amazon.com/HiLetgo-TTP223B-Capacitive-Digital-Raspberry/dp/B00HFQEFWQ/ref=sr_1_1?sr=8-1)                                                |
| USB Hub 3.0 Ports                        |      14.99    |     1    |   14.99    | [Amazon](https://www.amazon.com/UGREEN-Adapter-MacBook-Chromebook-Pixelbook/dp/B07PY87TBD/ref=sr_1_1_sspa?sr=8-1-spons&sp_csd=d2lkZ2V0TmFtZT1zcF9hdGY)                                                |
| ILI9225 TFT LCD Module                   |      12.49    |     1    |   12.49    | [Amazon](https://www.amazon.com/HiLetgo-ILI9225-176x220-Support-Arduino/dp/B00LSG5HI0/ref=sr_1_1?sr=8-1)                                                |
| Source 12 V 5 A DC Jack Output           |      9.98     |     1    |   9.98      | [Amazon](https://www.amazon.com/Converter-Transformer-100-240v-5-5x2-5mm-Security/dp/B0CW2PJQLJ/ref=sr_1_3?sr=8-3)                                                |
| M3 Bristol Screw Kit 2240 PCS            |     23.99     |     1    |   23.99     | [Amazon](https://www.amazon.com/Kadrick-M3-Assortment-M3x4MM-35MM-Printing/dp/B0CQNN6NY3/ref=sr_1_4?sr=8-4)                                                |
| M4 Bristol Screw Kit 1400 PCS            |     26.99     |     1    |   26.99     | [Amazon](https://www.amazon.com/Kadrick-M4-Assortment-M4x6MM-40MM-M3/dp/B0CQNPWSG4/ref=sr_1_4?sr=8-4)                                                |
| M3 Brass Standoffs Kit                   |     17.99     |     1    |   17.99     | [Amazon](https://www.amazon.com/Csdtylh-Male-Female-Standoff-Stainless-Assortment/dp/B06Y5TJXY1/ref=sr_1_3?sr=8-3)                                                |
| XH-M404 Voltage Regulator Module         |     9.99      |     1    |   9.99     | [Amazon](https://www.amazon.com/DAOKI-Regulator-Converter-Xl4016E1-Adjustable/dp/B07X8XPXP7/ref=sr_1_5?sr=8-5)                                                |
|                                          |               |   Total  |  389.18     |                                                                    |

Additionally, if you choose the RPi4, consider the next:

| Name                                     | Unitary value | Quantity | Subtotal   | Link         |
|------------------------------------------|---------------|----------|------------|--------------|
| RPi4 Starter Kit (4GB RAM)               |     102.99    |     1    |  102.99     | [Amazon](https://www.amazon.com/RasTech-Raspberry-Starter-Heatsink-Screwdriver/dp/B0C8LV6VNZ/ref=sxin_16_pa_sp_search_thematic_sspa?cv_ct_cx=rpi4&sbo=RZvfv%2F%2FHxDF%2BO5021pAnSA%3D%3D&sr=1-1-6024b2a3-78e4-4fed-8fed-e1613be3bcce-spons&sp_csd=d2lkZ2V0TmFtZT1zcF9zZWFyY2hfdGhlbWF0aWM)                                                |
| Mini Dual Speakers                       |      14.99     |     1    |   14.99    | [Amazon](https://www.amazon.com/XMSJSIY-Computer-Speaker-Speakers-Notebook/dp/B0D7L5JQJC/ref=sr_1_19?sr=8-19&xpid=oGv0nkOBESamg)                                                |
| USB C Male PCB                           |      5.67      |     1    |    5.67    | [Amazon](https://www.amazon.com/chenyang-Connector-Repair-Replacement-Adapter/dp/B00VJ946GU/ref=sr_1_14?sr=8-14)   |
|                                          |                |  Total   |   123.65    |                                                                                                          |

Otherwise, and you choose the RPi5, consider the next:

| Name                                     | Unitary value | Quantity | Subtotal   | Link         |
|------------------------------------------|---------------|----------|------------|--------------|
| RPi5 Starter Kit (8GB)                   |     145.99    |     1    |  145.99    | [Amazon](https://www.amazon.com/RasTech-Raspberry-Starter-Heatsink-Screwdriver/dp/B0CW1RL12G/ref=sr_1_2_sspa?sr=8-2-spons&sp_csd=d2lkZ2V0TmFtZT1zcF9hdGY&psc=1)                                                |
| Mini USB Speaker                        |      13.99     |     1    |   13.99    | [Amazon](https://www.amazon.com/HONKYOB-Speaker-Computer-Multimedia-Notebook/dp/B075M7FHM1/ref=sr_1_3?sr=8-3)                                                |
| USB C Male PCB  5A                      |      8.99      |     1    |    8.99    | [Amazon](https://www.amazon.com/Cermant-Connectors-Current-Adapter-Housing/dp/B0DRYFDWYC/ref=sr_1_18?sr=8-18)   |
|                                          |                |  Total   |   168.97    |                                                                                                          |

### Optional elements

The optional elements, mainly refer to the cameras, you can select one from:

| Name                                     | Unitary value | Quantity | Subtotal   | Link         |
|------------------------------------------|---------------|----------|------------|--------------|
| Maixsense A010 Depth Camera              |     36.99     |     1    |  36.99     | [Amazon](https://www.amazon.com/Sipeed-MaixSense-Onboard-Processor-Support/dp/B0BWM21YK8/ref=sr_1_1?sr=8-1)                                                |
| Astra S RGBD Camera                      |      89.97    |     1    |   89.97    | [Amazon](https://www.amazon.com/GFTVRCE-Somatosensory-Gesture-Recognition-Scanner/dp/B0C2H4QL5F/ref=sr_1_1?sr=8-1)                                                |
| UOS30A RGBD Camera                       |     139.93    |     1    |   139.93   | [Amazon](https://www.amazon.com/WayPonDEV-OS30A-Binocular-Structured-Avoidance/dp/B0C9PMDKSJ)   |

Additionally, if you are interested in AI applications on devices with constrained environments, you can try the CORAL TPU, which you can use to develop and optimize AI applications with Python and C++.

| Name                                     | Unitary value | Quantity | Subtotal   | Link         |
|------------------------------------------|---------------|----------|------------|--------------|
| Coral USB Accelerator Coprocessor        |     91.99     |     1    |  91.99     | [Amazon](https://www.amazon.com/Accelerator-coprocessor-Raspberry-Embedded-Computers/dp/B0CDGT75SH/ref=sr_1_2?sr=8-2) |

### Processes

As mentioned above, ORION can be build using 3D print processes and/or laser cut.

On one hand, with only 3D print, you may need between 750 gr to 1500 gr according how to specify to print the pieces. The cost of a 1Kg of PLA is 16.99 USB ([White PLA of ELEGOO](https://www.amazon.com/ELEGOO-Filament-Dimensional-Accuracy-Cardboard/dp/B0BM7446JH/ref=sr_1_1_sspa?sr=8-1-spons&sp_csd=d2lkZ2V0TmFtZT1zcF9hdGY)), and the estimated cost to 3D print the pieces if you give the material to a workshop is between 20 - 40 USDs.

On the other hand, if we cut the platforms and walls from MDF (wood) with laser, it can be used 1 m² of material with a stimated cost of [45 USDs](https://articulo.mercadolibre.com.co/MCO-619715581-lamina-tabla-madera-mdf-50-x-50-cm-x-5-unidades-_JM?searchVariation=83367775807#polycard_client=search-nordic&searchVariation=83367775807&position=39&search_layout=stack&type=item&tracking_id=4c45ce1a-0ed3-4007-afe6-bcfa04d6356b) and a process of cutting with a cost of 40 USD, it leaves only to print almost 300 gr.

Go to [Index](#index)

## Recommendations

1. It is recommended to use screws for Bristol wrenches, as the project is intended to allow modifications this type of screw is better in preventing wear and tear of the head.
2. It is recommended the usage of washers as the materials recommended for the project are MDF (wood) and PLA (or other polymeric materials for 3D printing).
3. You can replace the Bristol socked head screws for Bristol button head screws. However, if there are specifications to use button head screws, you cannot do the change to socked head screws.
4. All the pieces (platforms, spacers, supports and walls) can be 3D printed with PLA or PETG. But if you prefer so, you can use cut the platforms and walls with laser.

Go to [Index](#index)

## Electronics and schematics

Ahead you can find the instructions of assembly of the robot. However, you may get lost with the electronics, that is the reason that you can check them in this lesson.

### High level connections

Relates the connections to all the elements and how they are distributed.

![High Level Connections](https://github.com/DanielFLopez1620/orion_common/blob/main/docs/schematics/diagram_high_level_connections.png)

### Stack battery diagram

Indicates the distribution of the 18650 batteries, while also illustrating the connection to the BMS and the regulator.

![BMS_and_18650](https://github.com/DanielFLopez1620/orion_common/blob/main/docs/schematics/diagram_stack_page-0001.jpg)

### ESP32 for actuators connection

Presents the connection of the DC motors, driver and servos to the ESP32 of the first floor of the robot.

![1_esp32](https://github.com/DanielFLopez1620/orion_common/blob/main/docs/schematics/diagram_esp32_1_page-0001.jpg)

### ESP32 for interaction

Shows the connection of the touch sensor and the screen to the ESP32 located on the fourth floor of the robot.

![2_esp32](https://github.com/DanielFLopez1620/orion_common/blob/main/docs/schematics/diagram_esp32_2_page-0001.jpg)
### Warning on batteries

After reading and making some experiments on the battery stacks, we would like to warn the usage of certain models.

As mentioned by [oepngreenenergy @ Instructables](https://www.instructables.com/DIY-Professional-18650-Battery-Pack/) and [DanykCZ](https://danyk.cz/test18650_en.html), there are some 18650 batteries that may malfunction and are re-labeled to sold cheaper, for example, market companies with "Fire" in its name.

ORION with RPi4 is intended to work with 18650 batteries that can manage at least 2200 mA and ORION with RPi5 is intended to work with batteries of 3500 mA, so the stack (four paralell of three series) allow the proper function of the robot. Keep this in mind when buying your batteries for the robot, as this fail was the problem of the ORION 1.3.2 which is way you can find the change of batteries (red ones to blue ones) in [ORION stack changes](https://github.com/DanielFLopez1620/orion_common/wiki/Modifications-of-newer-versions-of-ORION#assembling-the-12-x-18650-battery-stack).

### Additional notes on Electronics

- The high level diagram was made on [Canva](https://www.canva.com/), and the Schematics diagram were made with [KiCAD](https://www.kicad.org/)
- The ESP32 Doit Model was taken from [doit-esp32-devkit-kicad by davidkleymann @ Github](https://github.com/davidkleymann/doit-esp32-devkit-kicad)
- The screen module was taken from [Symbol for ILI9341 @ Forum KiKad](https://forum.kicad.info/t/symbol-for-ili9341-320x240-lcd-with-touch/39123/2)
- The touch sensors, DC motors and regulator were made by the authors of this repository, it is just a illustrative connection model without footprint or CAD render.
- If you require a more detailed view, you can check the PDFs at [schematics](https://github.com/DanielFLopez1620/orion_common/tree/main/docs/schematics) directory.

## Steps for construction

The following steps are based on the ORION 1.3.2 hardware version. There may be changes that will be highlighted for future versions, this notes can be found in some steps or in the [Additional notes](#additional-notes) section.

<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 001</b>
  <p>Prepare a complete plate on your workspace</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P001.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 002</b>
  <p>Search for the DC motor supports, eight M3 x 10 mm socket head screws, eight M3 nuts and eight M3 flat washers. </p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P002.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 003</b>
  <p>With the help of pliers and a Bristol wrench, install the first motor support as shown in the image below. Make sure to tighten the screws strong enough to prevent vibrations as this can lead to fails with the movement of the robot.</p>
  <p><b>Update: </b> For version 1.5.1, the tolerance of the holes was fixed. If it doesn't fit with the four holes, make sure to thighten at least two and then expand the other holes to out the spacer by using a motor tool or a sand paper. Be careful as if you shatter too much material the control algorithms for the robot may fail.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P003.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 004</b>
  <p>Repeat the previous step on the other side to install the second motor support, again check if the screws are tight</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P004.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 005</b>
  <p>Prepare the DC motors and the four M3 x 5 mm screw recommended for the vendor to install the motors</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P005.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 006</b>
  <p>With the help of a screwdriver, tighten the motor screws and place the motor. Make sure that the cable ribbon aims to the center of the robot.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P006.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 007</b>
  <p>Repeat the motor installation on the other side.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P007.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 008</b>
  <p>Prepare two hex coupling for the DC motors, make sure they come with both of the prisoners that are required for ensuring the motor transmission to the wheel.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P008.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 009</b>
  <p>Place the coupling and tighten the prisoners, check that one of the prisoners is placed in a way it can press strong enough the flat side of the shaft.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P009.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 010</b>
  <p>Repeat the process to the motor on the other side.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P010.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 011</b>
  <p>Prepare the wheels (if the ring and the pneumatic comes separated, make sure to join them before proceeding) and a M4 x 6 mm screw.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P011.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 012</b>
  <p>Install the wheel so it matches the form of the coupling, then with the help of a Bristol wrench, put the M4 x 6 mm screw and tighten it.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P012.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 013</b>
  <p>Repeat the process for the other wheel, and you should be done with the DC motors. If you prefer so, you can test the motors after the installation to check everything is fine.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P013.jpg" width="400"/><br/>
</div>

If you want you check the connections of the motors, you can go to [DC Motor JGA25-371 datasheet](https://people.ece.ubc.ca/~eng-services/files/courses/elec391-data_sheets/MOT4-info.pdf)

<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 014</b>
  <p>Let's move on to the caster wheel, prepare your 1" caster wheel, four M4 hex standoffs female-male x 20 mm (better if they are not plastic), four M4 x 6 mm socket head screws, four M4 nuts, four M4 lock washers and four M4 flat washers. There is the possibility to exchange the M4 components into M3 if you do not have them. However, this implies to double up the number of flat washers.</p>
  <p><b>Update: </b> For version 1.5.1, the complete platform was modified to allow the option to add one (centered) or two (by the sides) of the caster wheel. If you want to add two caster wheel, double up the elements mentioned above.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P014.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 015</b>
  <p>Start by adding the M4 x 6 mm screws and the M4 flat washers to the spaces shown in the image below. Then, incorporate the hex spacers, tighten as strong as you can as this is one of the components that vibrate the most. If you are using M3 screws, it is recommended to add the flat washers on both sides.</p>
  <p><b>Update: </b> For version 1.5.1, if you want to install two caster wheels, search for the laterals M4 holes, there would be three were you can place the caster wheel following the same screw adjustment.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P015.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 016</b>
  <p>Add the caster wheel, and then add the lock washers and the nuts, tighten with the help of pliers.</p>
  <p><b>Update: </b> For version 1.5.1, repeat the process for the other caster wheel.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P016.jpg" width="400"/><br/>
</div>

If you want to know more about the changes implemented, check the [Additional notes](#additional-notes) section.

<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 017</b>
  <p>Prepare the motor driver, four M3 hex standoff female-male x 10 mm, four M3 flat washers, four M3 nuts and four M3 x 5 mm socket head screws.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P017.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 018</b>
  <p>Add the standoffs of the driver as shown in the image below. Consider adding the flat washers and nuts on the opposite side of the base.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P018.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 019</b>
  <p>Install the driver, make sure the heat sink aims to the external side of the robot and then tighten strong.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P019.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 020</b>
  <p>Prepare the energy regulator, the regulator support, four M3 round spacers x 5 mm, six M3 nuts, six M3 washers, four M3 x 12 mm socket head screws and two M3 x 10 mm socket head screws. </p>
  <p><b>Update: </b> For version 1.5.1, the regulator was changed from the LM2596 to the XH-M404 to hold more current and promote a better heat dissipation.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P020.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 021</b>
  <p>Install the regulator support by using the holes showed in the image below and adding the M3 x 10 mm screws with the nut and washer properly.</p>
  <p><b>Update: </b> For version 1.5.1, you do not need the round spacers and you may just use the two upper holes of the regulator as this one is bigger but still fits on the robot.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P021.jpg" width="400"/><br/>
</div>

For more information about the regulator change, check the [Additional Notes](#additional-notes) section.

<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 022</b>
  <p>Add the regulator by connecting it to the spacers, and then passing the M3 x 12 mm screw through, finally attaching them with the screw and nuts.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P022.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 023</b>
  <p>Prepare six M3 hex standoffs female-male x 10 mm, six M3 flat washers and six M3 nuts.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P023.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 024</b>
  <p>Add the spacers to the holes specified in the image below, this will serve for the support of the battery stack elements.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P024.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 025</b>
  <p>Put the car aside and let's prepare the spacers, prepare a 10 x 80 custom spacer with four M3 nuts, also consider a hammer and pliers.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P025.jpg" width="400"/><br/>
</div>

Go to [Index](#index)

<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 026</b>
  <p>With the help of the pliers, insert one M3 nut on the base lateral slots. If it doesn't fit due to tolerance issues, you can heat the nut a little and then place it. Be careful with this process.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P026.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 027</b>
  <p>Then, hit the nut with the hammer until it comes inside. Make sure to follow the position of the nut specified in the photo below.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P027.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 028</b>
  <p>Do not worry if it comes in and it doesn't match the hole, just make sure it is in the correct position and follow to the next step.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P028.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 029</b>
  <p>By using thinner pliers, push more the nut until it matches the holle. You can check by passing a screw and try to tighten, if it doesn't tight check the match of the holle.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P029.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 030</b>
  <p>Repeat steps 26, 27, 28 and 29 with nuts on the other edges as shown in the image below. We do not need to fill the eight holes, they are back up in case you break one of the other slots. You will have to complete sixteen (16) spacers, to follow to step 31 you can just to four but remember you will require the other twelve spacers.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P030.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 031</b>
  <p>Prepare four spacers, four M4 x 12 mm socket head screw, four flat washers and four M4 screws, also it is recommended to use a Bristol wrench alone as shown in the picture below.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P031.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 032</b>
  <p>Insert the M4 x 12 mm screw in the down part of the spacer, take advantage of the Bristol wrench and then rotate the spacer with the key inside in order to tighten the washer and nut as shown below. </p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P032.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 033</b>
  <p>Repeat the previous step for the four corners of the robot</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P033.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 034</b>
  <p>Invert the robot position, and connect the cables of the motors.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P034.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 035</b>
  <p>Select the power cables of the motor and connect them as shown in the image. If you prefer to change the order of the cables, remember to keep this in mind when checking the PlatformIO codes, the motor pin selection and which is the forward/backward port.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P035.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 036</b>
  <p>Prepare the 3 state switch, disassemble the nuts and indicator, and also search for the wall batteries piece.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P036.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 037</b>
  <p>Insert the 3 state switch as illustrated below. If the space isn't enough, use a sanding paper to make sure it enters properly.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P037.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 038</b>
  <p>Add the first nut and tighten it with the help of pliers</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P038.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 039</b>
  <p>Then add the state indicator and the plain washer.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P039.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 040</b>
  <p>Add the second nut, and secure the components inserted on the previous step. Then insert the protection foam of the switch.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P040.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 041</b>
  <p>Put the wall we just mounted to a side, and prepare the next components: six 18650 batteries, 2 battery holders (x3), a BMS module for 18650 batteries with capacity of 20 A, cable, tin (or solder), wire strippers and soldering iron.</p>
  <p><b>Update: </b> For version 1.5.1, the stack battery was changed, it is recommended you use the new one so it can work with the RPi5 and it can last longer for the RPi4. Then skip until step 61.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P041.jpg" width="400"/><br/>
</div>

For accessing the changes, go to the [Additional notes](#additional-notes) section or go directly to the [Modifying your ORION](https://github.com/DanielFLopez1620/orion_common/wiki/Modifications-of-newer-versions-of-ORION) wiki page.

<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 042</b>
  <p>Start the soldering iron, clean it and prepare your workspace. It is recommended to use tin with flux included.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P042.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 043</b>
  <p>Also, prepare the battery holder support plate, four M3 x 10 mm button head screws (recommended as the batteries may not fit when using socket head screws), four M3 nuts and four M3 washers, they will be used to position the battery holders.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P043.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 044</b>
  <p>Place the battery holders over the support and use the M3 x 10, nuts and washers to maintain it in its position with the help of a Bristol wrench.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P044.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 045</b>
  <p>Using a wire stripper prepare 6 cables of 10 cm, they will be used as the bridges for the BMS.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P045.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 046</b>
  <p>Make the connections on the points of 0 V, 3.7 V -4.2 V, 7.4 V -8.4 V and 11.1 V -12.6 V by using the soldering iron and tin. Do not forget to wear a face mask for this purposes. </p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P046.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 047</b>
  <p>Connect the 0V point or ground of the batteries to the port specified in the picture below.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P047.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 048</b>
  <p>Proceed to weld the 4.2 connector with the cables that come from the 3.7 V -4.2 V section of the battery holder.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P048.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 049</b>
  <p>Do the same process for the other two positions, so this will achieve to generate the bridge of two parallels of 3 series of 18650 batteries.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P049.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 050</b>
  <p>Weld the output (+/-) ports of the BMS, this allow us to input energy to the batteries when charging but also generate an output for our robot, the state will depend on the 3 state switch used below.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P050.jpg" width="400"/><br/>
</div>

Go to [Index](#index)

<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 051</b>
  <p>Add protection to the connection in order to prevent electrical issues.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P051.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 052</b>
  <p>Before proceeding make sure the batteries still fit on the battery holder and that the cables welding is strong enough (pull and push it to test resistance). If there are problems, change the weld or the cables, as supplying energy is very important for the robot to work.</p>
  <br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 053</b>
  <p>According to your batteries, you may need to stack additional battery holders, you can add parallel connections to it by using the same method to stack an additional floor that will still fit on the robot, so you can achieve a max of twelve batteries.</p>
<br/>
</div>

For more information on changes of the energy stack, check the [Additional comments sections]()

<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 054</b>
  <p>Coming back to topic, prepare your multi-meter and test the continuity between all the cables, make sure to test the connection from the contacts of the batteries too.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P054.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 055</b>
  <p>Also, make sure to check the continuity on the BMS module, for now without the batteries.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P055.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 056</b>
  <p>Add the first two batteries and measure the voltage between the GND and first contact with the batteries, in the first section it should display you with a range of voltage between 3.7 V - 4.2 V .</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P056.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 057</b>
  <p>Add the other four batteries, check the voltage between GND and the second contact point, do the same for the third contact point. You should get a voltage of 7.4 V - 8.4 V for the second point and a 11.1 V - 12.4 V for the third one. </p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P057.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 058</b>
  <p>You can do additional test by removing batteries of the stack and check the parallels and series, if one point isn't correctly connected, do it again. When you are done, remove the original cables and/or protect them to avoid short circuits.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P058.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 059</b>
  <p>USing the output of the stack you just created (+/- connections from the BMS), test the motors and check if the power is enough to move them. If not, check the stack again.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P059.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 060</b>
  <p>After the test with the motors, make sure to take out the hat of the L298N driver that powers it by using the same input as the motors.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P060.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 061</b>
  <p>Prepare the stack with four socket head M3 x 5 mm, four nuts and four flat washers. </p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P061.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 062</b>
  <p>Place the stack and add screws tot he six standoffs added on step 023, be careful with the cables that go down the stack as you may pressure them with the first floor platform.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P062.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 063</b>
  <p>Prepare the wall where we mounted the 3 state switch and six socket head screws M3 x 8 mm.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P063.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 064</b>
  <p>Install the wall as shown in the picture, you can add washers (this is recommended if you are using 3D print).</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P064.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 065</b>
  <p>Using the cable of the output of the BMS, measure the distance to the 3 state switch and cut it properly (ensure it is not too tight or too loose as you may need to place it or move it differently while following the steps).</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P065.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 066</b>
  <p>Connect the cables to the switch by using a screw driver to the middle connectors as the BMS output can be used to power on the componennts of the robot (ON up) or to charge the batteries (ON down). Make sure to remember which is + and which is -.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P066.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 067</b>
  <p>Add cables to the part other connectors, remember that the two above will be used for the charging of the robot and the two below for connecting to the robot system.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P067.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 068</b>
  <p>Add a mark on the switch to help you remember the polarity of the cables on the switch, double check this to prevent issues ahead.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P068.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 069</b>
  <p>Extend the cable intended for supplying energy to the robot, weld the tips and insert them on the regulator</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P069.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 070</b>
  <p>Activate the switch for the robot output and check the input voltage on the regulator. </p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P070.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 071</b>
  <p>Take 15 cm of the duplex cable, cut it, expose the tips with the help of a wire strippers and weld the tips by using tin and a soldering iron.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P071.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 072</b>
  <p>Do not forget to test continuity with a multi-meter or DVM.</p>
  <br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 073</b>
  <p>Connect the duplex cable you just prepared from the input of the regulator tot he input of the 12 V and GND of the motor driver. This is done as the motors require 12 V to work properly.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P073.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 074</b>
  <p>Insulate the cables on the input of the driver and the regulator, then check there is no short circuit.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P074.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 075</b>
  <p>Prepare more duplex cable, this time at least 35 cm, expose the tips at one side of the wire with a wire stripper and weld them.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P075.jpg" width="400"/><br/>
</div>

Go to [Index](#index)

<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 076</b>
  <p>Insert the cable you just prepared to the output of the regulator.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P076.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 077</b>
  <p>Power on the circuit, and set the output of the regulator to 5 V. Validate with a multi-meter or DVM.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P077.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 078</b>
  <p>Rotate the mobile base to get access to the cables and prepare wires of the sames colors to the pending ones for the motors, a wire strippers, tin and a soldering iron. Due to the cables being a little short they need an extension.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P078.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 079</b>
  <p>Weld the wires to ensure they are at least 7.5 cm longer (you can do them longer if you want to manipulate them easier. Just, keep in mind that you will need a better organization of the wires). After you weld them, insulate the union and check resistance (pull them and test it).</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P079.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 080</b>
  <p>Pass the wires through the spaces indicated in the image below. Also, keep in mind the pink notes for the direction of the motors.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P080.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 081</b>
  <p>Connect the power wires of the DC motors as shown in the picutre, if you decide to change the order, keep this in mind when running the controller and hardware interface.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P081.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 082</b>
  <p>Let's prepare now the second floor, so grab another complete platform, the LD19 LIDAR, three M3 hex standoffs x 10 mm, three M3 x 5 mm socket head screws, three M3 flat washers and three M3 nuts.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P082.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 083</b>
  <p>Place and tighten the standoffs as shown in the picture below.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P083.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 084</b>
  <p>Place the LIDAR above the spacer, consider where you point the arrow that indicates the LIDAR (there is a small triangle on top of the sensor). Then using the screws, ensure it keeps in position, be careful when treating this sensor, for now you can leave the plastic protections.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P084.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 085</b>
  <p>Prepare a ESP32 (30 pins DOIT dev Kit), a terminal adapter for ESP32 (30 pins), four M3 hex standoffs x 6 mm, four M3 flat washers and four M3 nuts.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P085.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 086</b>
  <p>Add the spacers pointing the opposite side of the LIDAR. Make sure they are tight and ensure using the flat washers with the nuts.</p>
  <p><b>Update: </b> For version 1.5.1, the ESP32 Terminal Adapter holes may be moved by 2.5 mm - 5 mm towards the LIDAR, this change was implemented so the cable fits better.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P086.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 087</b>
  <p>Place the ESP32 Terminal Adapter as shown in the image below, where the USB / micro USB input for the ESP32 aims to the outside of the robot. Use the screws to keep it in place.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P087.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 088</b>
  <p>Now, prepare two MG996r servos, two servo supports, six M3 x 12 mm socket head screws, six M3 flat washers, six M3 nuts, eight M4 x 10 mm socket head screws, eight M4 nuts and eight M4 flat washers.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P088.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 089</b>
  <p>Place the servo support by using the M3 screws, nuts and flat washers as shown in the image below.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P089.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 090</b>
  <p>Repeat the process for the other side with the pair of the motor support. Ensure both pieces are tight as the servo may force these parts if the arm get stuck.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P090.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 091</b>
  <p>Place the servos as illustrated below, be careful when passing the wire for the hole as it may get stuck if the 3D print get a little bigger at that point. Do not forget to check the servos before and after installing them.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P091.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 092</b>
  <p>Add the M4 screws to place and ensure the servo position.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P092.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 093</b>
  <p>Repeat the usage of the M4 screws, nuts and washers with the other servo motor.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P093.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 094</b>
  <p>Change the position of the wires, take advantage of the template so you ensure a helpful position for future placing.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P094.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 095</b>
  <p>Add the servo connections to both of the motors. If you are using 3D print ones, try to force it with the help of a screw. Otherwise, and you are using the metallic ones, just make sure to put them properly.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P095.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 096</b>
  <p>Place the second floor and check that the elements you connected fit.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P096.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 097</b>
  <p>Remove the floor now, prepare some pliers as the connections are going to get started. If possible, mark the cables with the help of a black marker or color tape.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P097.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 098</b>
  <p>Cut and open the duplex cable, prepare additional (and thinner cable), the wire strippers. Here we aim to divide the power of the servomotor of the first floor to the rest of the circuit that will go to other floors.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P098.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 099</b>
  <p>Also prepare the soldering iron, tin and insulate tape. After cutting the cable (taking the picture of reference) let's move on to solder, we are going to keep red cables for + connections and black for - connections. In the case of the orange (+) and white (-) cables, its purpose is to light the optional servo on the third floor.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P099.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 100</b>
  <p>Weld and add tin to the tips of the duplex cable at the output of the regulator. Then solder the cables as mentioned in the previous step</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P100.jpg" width="400"/><br/>
</div>

Go to [Index](#index)

<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 101</b>
  <p>With a multi-meter or DVM check continuity from the regulator to the tips of the welded wirs.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P101.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 102</b>
  <p>For now, leave the welded wires exposed as we will take advantage of the power cables of the encoders. As a comment, you can use non-welding techniques for the union, just ensure that they keep connected.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P102.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 103</b>
  <p>Pass the wires (duplex and white/orange pair) for the hole specified on the image below.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P103.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 104</b>
  <p>Place the cables as suggested below, and weld the blue and black cables to the motor, to the 5 V and GND connections that were made 4 steps ago. This are the cables to power on the motor encoders. After you are done, do not forget to insulate them, for example, with insulate tape.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P104.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 105</b>
  <p>Using the red and black wires welded before, connect them to the servo motors for powering them up in the future. Make sure to connect them properly, as the red goes with the red and the black goes with the brown.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P105.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 106</b>
  <p>Prepare two male-male wires (in this case the convention for color is orange), and keep in mind the motors sight to make the proper connection in the next step.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P106.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 107</b>
  <p>Connect the left servo to the GPIO 25 of the ESP32, and for the right servo use the GPIO 23. Then, prepare four male-female wires (preferably use purple and gray)</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P107.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 108</b>
  <p>Let's proceed to make motor driver connections. For IN1 and IN2 use gray cables and connect them to the GPIO 19 and 18 respectively. For the IN3 and IN4 use purple cable and connect them to the GPIO 21 and 22 respectively.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P108.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 109</b>
  <p>Ensure that the cables aren't tangled as the platform of the second floor will be rotated after finishing the connections. On purpose on that, prepare two male-female yellow cables.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P109.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 110</b>
  <p>The yellow cables would be used for the PWM pins (ENA and ENB), so connect the ENA to the GPIO 16 and the ENB to the GPIO 17. Then prepare wire and a shovel tip screwdriver.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P110.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 111</b>
  <p>Then proceed with connecting the cables you just prepare to the VIN and GND pins of the ESP32, by using the screws of the terminal adapter. In this case, the yellow cable is for + polarity and the white wire is - polarity.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P111.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 112</b>
  <p>Connect this wires to the driver pints, the yellow one with the 5 V screw driver pin and the white one with the GND to create a common ground that includes the motors.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P112.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 113</b>
  <p>Double check the wire connections make until this point. All of the connections made are going to be used as outputs (excluding the power ones). Then grab the yellow cables of the motors, they are the channel A of the encoders and place them on the GPIO 32 (left motor) and GPIO 34 (right motor). </p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P113.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 114</b>
  <p>Grab the connections for the channel B of the encoders (green wires coming from the motors), and connect them to the ESP32, in this case the channel B of the left motor goes to the GPIO 33; for the other case (right motor) it will go on GPIO 35. </p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P114.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 115</b>
  <p>All the connections of the first floor must be completed at this point, so the next step is to re-orientate the second floor (make sure the arrow of the LIDAR is pointing to the front of robot, which is to the wall where the switch is.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P115.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 116</b>
  <p>Ensure the position of the cables by using insulate tape, you can change the element to joint the cables if you prefer.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P116.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 117</b>
  <p>Extend the power cables vertically and keep in hand the scissors and more insulate tape. Also, do not forget to prepare the LIDAR serial and its proper wire.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P117.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 118</b>
  <p>Connect the LIDAR to the serial device.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P118.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 119</b>
  <p>Taking care of the wires, move the serial device to the side and it will be positioned to ease the cable management by using the custom spacers. So, prepare more insulate tape.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P119.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 120</b>
  <p>Ensure the serial device is hold tight, also do not forget to leave space to the micro USB connection and take care of the cables, do not push/pull them too hard.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P120.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 121</b>
  <p>As the micro USB cable that comes with the LIDAR is short, replace it with one longer. The connection will be made with a RPi located on the four flour, so consider this distance when estimating the cable length.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P121.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 122</b>
  <p>Connect the cable and place it with insulate tape as suggested below.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P122.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 123</b>
  <p>Prepare four custom spacers, the ones we prepare on steps 25 - 30, four M4 x 16 mm socket head screws, four M4 nuts and four M4 flat washers.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P123.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 124</b>
  <p>Insert a M4 screw into the custom spacer and connect it to one of the corners, and then tighten by using the flat washer and the nut. Remember that you can rotate the spacer to help you on this process, also you can insert a Bristol wrench and keep in position the screw while tighten with the help of pliers.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P124.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 125</b>
  <p>Repeat the process for the second spacer, in this case, check that you can easily move the LIDAR's cable to pass along this support, if not move the insulate tape.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P125.jpg" width="400"/><br/>
</div>

Go to [Index](#index)

<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 126</b>
  <p>Repeat the process of installation of the other two custom spacers.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P126.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 127</b>
  <p>Pause for a moment, and check that everything holds on position.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P127.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 128</b>
  <p>Prepare two servo walls, and eight M3 x 8 mm screws.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P128.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 129</b>
  <p>Place the servo wall on the side of the robot between the first and second floor, then by using the screws, connect it to the robot. Validate that the hole math the servo connection. Repeat the process on the other side.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P129.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 130</b>
  <p>Prepare the arms and two M3 x 15 mm socket head screws.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P130.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 131</b>
  <p>Insert the screws inside the arms holes, and connect to the servo connection. Ensure that the arms in horizontal position are on the middle of its amplitude of movement (in this case the servos are 0° to 180°, so they should be at 90°). You can ensure this by programming the ESP32 on the first floor with a simple calibration program.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P131.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 132</b>
  <p>Prepare a USB C cable (or a micro USB cable, according your ESP32), then connect it to your ESP32 and pass the cable as shown in the image below.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P135.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 133</b>
  <p>Prepare the regulator wall and four M3 x 8 mm </p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P132.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 134</b>
  <p>Install the wall and check that you can watch the regulator and that the driver have access to ventilation.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P133.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 135</b>
  <p>The first floor is done. Check if the wheels doesn't have contact with the lateral walls. If it is so, it is recommended to dismount the lateral walls and with the help of a motor tool or files or sand paper.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P134.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 136</b>
  <p>Do not forget the cable of the ESP32 that is in charge of the actuators (DC motor and servos)</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P136.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 137</b>
  <p>If you prefer so, you can add extra tape to ensure the position of the components.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P137.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 138</b>
  <p>Now grab the two cables of the LIDAR and the ESP32 and ensure them to the column, leave space for adding the nut and washer later.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P138.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 139</b>
  <p>If you intend to use the recommended speakers for RPI4, prepare them along with the bases and four M3 x 10 mm socket head screws, four M3 washers and four M3 nuts. If you intend to use the single speaker recommended for the RPI5, check the instructions on additional notes and skip until the step 144. Finally, do not forget to prepare the complete plate that will serve as third floor.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P139.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 140</b>
  <p>Take the speaker support and place it as the image below by using two M3 x 10 mm screws, two M3 washers and two M3 nuts.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P140.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 141</b>
  <p>Avoid to put them on the servo holes used previously with the second floor.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P141.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 142</b>
  <p>Repeat the process for the other motor support.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P142.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 143</b>
  <p>Take off the adhesive protections of the speakers, and place them on the speaker supports.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P143.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 144</b>
  <p>If you intent to use the Maixsense A010 and the G-Mov module, consider the next steps, otherwise drag your attention to the additional notes section and move to step 152 (ignore the cameras if your selection is different). If it is the case, prepare the Maixsense A010, its USB-C cable, the Maixsense custom support, two M3 x 10 mm socket head screws, two M3 x 8 mm socket head screws, four M3 nuts and four M3 flat washers.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P144.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 145</b>
  <p>Join the Maixsense with its support by using the M3 x 8 mm screws, M3 nuts and M3 washers.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P145.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 146</b>
  <p>Then place the support by using the holes illustrated in the image below, use the M3 x 10 mm screws, M3 nuts and M3 washers.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P146.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 147</b>
  <p>Connect the USB-C cable of the Maixsense.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P147.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 148</b>
  <p>Prepare the G-Mov module.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P148.jpg" width="400"/><br/>
</div>

For more information on the G-Mov module, check the [G-Mov Project Github Repository](https://github.com/DanielFLopez1620/G-Mov_Project).

<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 149</b>
  <p>Connect the cables of the accelerometer (MPU6050-GY521 module), for 5V, GND and I2C interface connections, remember the colors you select for them.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P149.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 150</b>
  <p>Prepare four M3 nuts and four M3 flat washers, and do not forget he G-Mov module.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P150.jpg" width="400"/><br/>
</div>


Go to [Index](#index)

<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 151</b>
  <p>Before moving on, make sure that both pairs of power cables are there too. You can insulate tape to keep them in place with the custom spacer.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P151.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 152</b>
  <p>Place the G_Mov module on the proper holes. Also prepare other four custom spacers, four M4 x 16 mm socked head screws, four M4 nuts and four M4 flat washers.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P152.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 153</b>
  <p>When moving to step 154, be careful with the cables and wires on the floors below.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P153.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 154</b>
  <p>Put the third floor in position and pass the power cables over the same hole as the level below.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P154.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 155</b>
  <p>Then, pass the USB cables for the LIDAR and ESP32 too.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P155.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 156</b>
  <p>Connect the power cables (orange and white, or + / -) to the servo of the G-Mov module. IF you are not using the G-Mov module, ignore this step but ensure that the cable doesn't produce a short circuit.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P156.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 157</b>
  <p>Use insulate tape to keep the cables in a secure position.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P157.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 158</b>
  <p>You can add more tape if you want. However, do not attach the accelerometer wires to this floor as they are going to be connected on the next floor, so keep them easy to manipulate.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P158.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 159</b>
  <p>If the cable of the speakers it too long, use insulate tape to manage it better.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P159.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 160</b>
  <p>Also, place the volume control system with tape.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P160.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 161</b>
  <p>Double chack the cable connections as we are going to add the next floor.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P161.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 162</b>
  <p>Prepare two M4 x 12 mm, two M4 flat washers and two M4 nuts.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P162.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 163</b>
  <p>Ensure the third floor base as shown in the image below, in these point there won't be any other custom spacer.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P163.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 164</b>
  <p>Prepare four custom spacers, four M4 x 16 mm screws, four M4 flat washers and four M4 nuts.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P164.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 165</b>
  <p>Install two spacer on the points illustrated below, use two screws, two nuts and two washers. Do not forget to help you with pliers.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P165.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 166</b>
  <p>Add the other two spaces following the same line of previous floors, remember that you can rotate the spacers in order to help you when tightening them.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P166.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 167</b>
  <p>Search for the LIDAR walls (2 flidar and 2 llidar walls) and sixteen M3 x 8 mm socket head screws.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P167.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 168</b>
  <p>Put the first wall on the back of the robot, and keep it in place with the help of four screws. You can add additional (four) washers, this is recommended to strengthen the joints.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P168.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 169</b>
  <p>Repeat the process with the lateral wall, keep in mind that the front and lateral wall have different lengths. Also, ensure the correct position of the spacers when joining the walls. You can add additional (four) washers.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P169.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 170</b>
  <p>Proceed to add the wall of the LIDAR floor that goes on the front of the robot. You can add additional (four) washers.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P170.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 171</b>
  <p>Add the last wall of the LIDAR by using the last four screws asked above. You can add additional (four) washers.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P171.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 172</b>
  <p>Prepare the lateral curve walls. If you are using the lateral speakers ensure they have the speaker sound holes. Otherwise, as you are using the single USB speaker, use the curve wall without the sound holes. Also, prepare eight M3 x 8 mm socket head screws.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P172.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 173</b>
  <p>Add one lateral wall as shown in the image below. You can add additional (four) washers in 
order to better placement.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P173.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 174</b>
  <p>Add the other wall, following the same reference. You can add additional (four) washers.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P174.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 175</b>
  <p>Prepare two digital touch sensor, two touch sensor supports, four M2.5 x 16 mm socket head screws, four M2.5 nuts, four M2.5 flat washers and six cables (it is recommended that they are 2 blacks, two reds and two green/blue).</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P175.jpg" width="400"/><br/>
</div>

Go to [Index](#index)

<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 176</b>
  <p>Connect the cables following that red ones are for 5 V, black ones for GND and green/blue ones are for signal. This may vary if you do not use the same sensors as suggested on the list and it will also affect that the supports won't fit.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P176.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 177</b>
  <p>By using the M2.5 screws pass them to connect the supports with the sensors. Be careful when tightening the screws, if you note flexion on the sensors PCBs try changing the supports.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P177.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 178</b>
  <p>Pass the wires through the hole shown below and place the sensor as suggested.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P178.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 179</b>
  <p>Then, using the screw holes present, place the touch sensor and tighten by using the washers and nuts on the other side. You can help your self with pliers.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P179.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 180</b>
  <p>Repeat the process for the second touch sensor on the other side.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P180.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 181</b>
  <p>At this point, the robot should look like this.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P181.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 182</b>
  <p>As a brief interruption, note, that you can use the plates of ORION to create different structures to test with the robot or create your own versions of ORION, for example, we have here a little demo of a minimalist (and unstable) configuration to test the control algorithm you may implement with the DC motors.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P182.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 183</b>
  <p>Coming back to the assembly process, prepare a complete floor, two custom spacers, two M4 x 12 mm socket head screws, two M4 flat washers and two M4 nuts.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P183.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 184</b>
  <p>Install the spacers in the position presented in the image below</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P184.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 185</b>
  <p>Prepare a RPi, a booted SD card (Ubuntu 24.04), a ESP32 30 pins, a ESP32 Terminal Adapter of 30 pins, eight M3 female-male hex standoff x 10 mm, eight M3 x 5 mm socked head screws, eight M3 flat washers and eight M3 nuts.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P185.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 186</b>
  <p>Add four standoffs, four M3 nuts and four M3 washers as shown in the image below. This is where the RPi will be placed.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P186.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 187</b>
  <p>Mount the RPi by using the M3 x 5 mm screws.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P187.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 188</b>
  <p>Insert the micro SD card of the robot system.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P188.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 189</b>
  <p>Now, add the spacers for the ESP32 (do not forget the washers and nuts) in the position shown below.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P189.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 190</b>
  <p>Mount the terminal adapter as recommended with the M3 x 5 mm screws that are left. The enable pin is mounted on the right upper corner based on the photo below. </p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P190.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 191</b>
  <p>Place the ESP32, in this case the USB-C / Micro USB connector aims to the center of the robot.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P191.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 192</b>
  <p>Add a USB Hub to connect more devices.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P192.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 193</b>
  <p>Bring back the rest of the robot and keep in hand the fourth floor.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P193.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 194</b>
  <p>Mount the next floor and make sure you pass all the cables (accelerometer wires, LIDAR cable, ESP32 of first floor cable, power cable and touch sensors wires) to the fourth floor.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P194.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 195</b>
  <p>Prepare the last two custom spacers, four M4 x 16 mm socket head screws, four M4 flat washers and four M4 nuts.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P195.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 196</b>
  <p>Join the fourth floor with the middle spacers by using one M4 x 16 mm screw, one M4 nut and one M4 washer, if you do not reach to put the nut, get help of a magnet.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P196.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 197</b>
  <p>Repeat the previous step for the other side. And add the other two spacers as we have been making with the rest of them.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P197.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 198</b>
  <p>Connect the camera ribbon (extended) to the RPi.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P198.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 199</b>
  <p>Connect the Maixsense USB port.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P199.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 200</b>
  <p>Connect the speaker jack and power cables.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P200.jpg" width="400"/><br/>
</div>


Go to [Index](#index)

<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 201</b>
  <p>Connect the LIDAR USB cable, if it too long, tangle it and ensure it with insulate tape.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P201.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 202</b>
  <p>Connect the ESP32 cable (of the first floor) to the USB Hub.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P202.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 203</b>
  <p>Search for a USB C cable for the second ESP32, and connect it.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P203.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 204</b>
  <p>Then connect the second ESP32 to the USB Hub.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P204.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 205</b>
  <p>Review the connections before proceeding.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P205.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 206</b>
  <p>Now, add the wires of the accelerometer of the G-Mov module to the RPI. The pins are 5V, GND, SDA, SCL. In this case, the red wire corresponds to the 5V, the black one to the GND, the blue one to SCL and the green one to SDA.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P206.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 207</b>
  <p>Also, connect the signal wire of the G-Mov module, connect this to the GPIO 16.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P207.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 208</b>
  <p>Connect the signal wires (green) of the two already installed modules. Also, prepare two additional male-female cables of at least 15 cm. The connections of the touch sensors to the ESP32 would be: Right lower sensor D2, right upper sensor D4, left lower sensor D35, left upper sensor D34.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P208.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 209</b>
  <p>Prepare your tools for welding and more cable/wires.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P209.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 210</b>
  <p>Cut the duplex power cable to be a little higher than the column. Make sure the robot is off or you may provoke a short circuit with your tool.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P210.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 211</b>
  <p>After you have made the cut, start thee robot and check the polarity if you have forgotten it or the mark is gone. Then mark it again to not forget about it.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P211.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 212</b>
  <p>Also, ensure with the multimeter that the voltage isn't higher of 5.1 V as you may damage the RPi.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P212.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 213</b>
  <p>With the help of wire strippers, expose the tips of the touch sensors' power cables.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P213.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 214</b>
  <p>Let's weld the 5V contacts on this floor. However, you should add two more red cables (at least of 10 cm) for the pending touch sensors and connect and additional cable to power on the robot pin (yellow on the image). Once they are ready, tangle them and weld them with the positive cable of the duplex.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P214.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 215</b>
  <p>After welding, make sure it is strong enough.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P215.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 216</b>
  <p>Repeat the process for the - or GND wires, do not forget to add the two additional GND cables for the touch sensors and the GND for the USB-C connector.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P216.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 217</b>
  <p>Prepare a USB-C male port that allows between 3 A - 5 A of current, weld the inputs. We won't use the data pins.</p>
  <p><b>Update: </b> For version 1.5.1, it is mandatory to use a port that allows 5 A of current due to the change of the battery stack.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P217.jpg" width="400"/><br/>
</div>

To check more about the changes, you can go to the [Additional Notes](#additional-notes) section.

<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 218</b>
  <p>Insulate the connections we just made (USB C male connector and 5V/GND welds).</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P218.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 219</b>
  <p>Prepare the screen ILI9225 and 8 male-female wires.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P220.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 220</b>
  <p>Proceed to connect the cables as shown in the image.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P221.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 221</b>
  <p>Then, make the connections to the ESP32. If the image is not clear, check the next step.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P222.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 222</b>
  <p>Here is another view of the connections, made separately of the robot.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P219.jpg" width="400"/><br/>
</div>

For more details on the connection, check the [ILI9225 Wiki](https://github.com/Nkawu/TFT_22_ILI9225/wiki#connecting-tft-to-an-esp32) for ESP32 connections.

<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 223</b>
  <p>Prepare teh screen support and four M3 x 10 mm socket head screws, with four M4 flat washers and four M4 nuts.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P223.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 224</b>
  <p>Connect the screen to the support by using the elements mentioned in the previous step, be careful to not disconnect the screen.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P224.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 225</b>
  <p>Prepare the back plate of the third floor (a standard front wall if using RPi4 or the speaker front wall if using the RPi5), four M3 x 8 mm socket head screws, four M3 flat washers and four M3 nuts.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P225.jpg" width="400"/><br/>
</div>

Go to [Index](#index)

<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 226</b>
  <p>Place the plate as shown in the image below, you can also use this plate for the RPi4 version in case you want to manually control volume of the dual speakers.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P226.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 227</b>
  <p>Prepare the screen walls and eight M3 x 8 mm socket head screws.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P227.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 228</b>
  <p>Start by adding one as shown in the image below. Repeat the process on the other side.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P228.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 229</b>
  <p>Prepare a half plate, four M4 x 12 mm screws, four M4 flat washers and four M4 nuts.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P229.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 230</b>
  <p>Place the last floor and make sure to pass the touch sensor wires through the holes specified below.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P230.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 231</b>
  <p>Add the M4 screw to one corner to ensure the floor. If the access is difficult, consider using pliers or a magnet, be careful with the rest of the wires.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P231.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 232</b>
  <p>Repeat the process for every corner of the robot.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P232.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 233</b>
  <p>Prepare the last two touch sensors.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P233.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 234</b>
  <p>Connect the touch sensors properly.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P234.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 235</b>
  <p>Prepare the touch sensor supports, four M2.5 x 16 mm socket head screws, four M2.5 flat washers and four M2.5 nuts. Make the connections and tighten them.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P235.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 236</b>
  <p>Prepare two screen joints, four M3 x 12 mm socket head screws, four M3 nuts and eight M3 flat washers.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P236.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 237</b>
  <p>Add the joints to the screen with the help of two screws, two nuts and four washers.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P237.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 238</b>
  <p>Place the screen support as shown in the image. Also, check that the touch sensor are well placed.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P238.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 239</b>
  <p>Add the screws to place the joints on the last floor, if you do not reach, help you with a magned or thin pliers.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P239.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 240</b>
  <p>Search for a jack female connector and prepare a screwdriver.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P240.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 241</b>
  <p>Make the connections, do not forget to double-check polarity, and place it. You can use hot glue to keep it in position.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P241.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 242</b>
  <p>Prepare the RPi wall and four M3 x 8 mm screws. Place this last wall.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P242.jpg" width="400"/><br/>
</div>
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Step 243</b>
  <p>And you are done, you are ready to start and play with your own ORION.</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.3.2_com/P243.jpg" width="400"/><br/>
</div>

Go to [Index](#index)

## Results

Other photos of the robot you can check with are:

- Version 1.3.2:

<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Let's have one view</b>
  <p>A little shutdown...</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.5.1_com/A055.jpg" width="400"/><br/>
</div>


- Version 1.3.4:
<div style="display: inline-block; text-align: center; margin: 10px;">
  <b>Let's have another view...</b>
  <p>It is better</p>
  <img src="https://github.com/DanielFLopez1620/orion_common/blob/main/docs/V1.5.1_com/A058.jpg" width="400"/><br/>
</div>


Go to [Index](#index)

## Additional notes

Check the changes below as they are modifications made to the version 1.3.2 in order to improve the robot.

- A space for the servo's cable was added to the servo supports, so it prevents damaging the cable and ease the task of placing the servo.
- The ESP32 were moved 2.5 mm to the center of the robot, in prevent the USB cable to flexing too much.
- The LM2596 regulator was changed after having problems with current drown and too much heat, it was replaced by the [XH-M404 Voltage Regulator Module](https://www.amazon.com/DAOKI-Regulator-Converter-Xl4016E1-Adjustable/dp/B07X8XPXP7/ref=sr_1_5?sr=8-5). It uses the same regulator support. However, it only goes attached on the top holes of the support.
- Now, you can use two caster wheels on the base platform to improve equilibrium of the robot. It was added for another reason, too prevent excessive flexing on the first floor.
- The stack of batteries was replaced, from 6 batteries to 12 batteries, as the charge of the robot with the RPi4 was only about 40 minutes and for the RPi5 wasn't even enough.
- Now, it is recommended to use the USB-C 5 A port to weld the RPi connector after the changes of batteries.

For more details, check the [Modifications to your ORION robot](https://github.com/DanielFLopez1620/orion_common/wiki/Modifications-of-newer-versions-of-ORION) wiki page.

Go to [Index](#index)