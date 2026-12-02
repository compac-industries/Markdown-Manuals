
![image](Compac_front_page.png)


<font size ="7">

# Pay at Pump Module 

<font size ="3">

<font size ="7">

Installation and Service Manual<BR>

<font size ="3">

Updated 2 December 2026

<font size ="5">

**Pay at Pump Module**

<font size ="3">

![image](PaP_module_for_front_page.png)


**Conditions of Use**
<font size ="3">

- Please read this manual completely before working on, or making adjustments to the Compac Pay at Pump Module<BR>
- Compac Industries Limited accepts no liability for personal injury or property damage resulting from working on or adjusting the equipment incorrectly or without authorization.<BR> 
- Along with any warnings, instructions, and procedures in this manual, you should also observe any other common sense procedures that are generally applicable to equipment of this type.<BR>
- Failure to comply with any warnings, instructions, procedures, or any other common sense procedures may result in injury, equipment damage, property damage, or poor performance of the Compac equipment<BR>
- The major hazard involved with operating the Compac C5K processor is electrical shock. This hazard can be avoided if you adhere to the procedures in this manual and exercise all due care.<BR>
- Compac Industries Limited accepts no liability for direct, indirect, incidental, special, or consequential damages resulting from failure to follow any warnings, instructions, and procedures in this manual, or any other common sense procedures generally applicable to equipment of this type. The foregoing limitation extends to damages to person or property caused by the Compac C5K processor, or damages resulting from the inability to use the Compac C5K processor, including loss of profits, loss of products, loss of power supply, the cost of arranging an alternative power supply, and loss of time, whether incurred by the user or their employees, the installer, the commissioner, a service technician, or any third party.<BR> 
- Compac Industries Limited reserves the right to change the specifications of its products or the information in this manual without necessarily notifying its users.<BR>
- Variations in installation and operating conditions may affect the Compac C5K processor's performance. Compac Industries Limited has no control over each installation's unique operating environment. Hence, Compac Industries Limited makes no representations or warranties concerning the performance of the Compac C5K processor under the actual operating conditions prevailing at the installation. A technical expert of your choosing should validate all operating parameters for each application.<BR>
- Compac Industries Limited has made every effort to explain all servicing procedures, warnings, and safety precautions as clearly and completely as possible. However, due to the range of operating environments, it is not possible to anticipate every issue that may arise. This manual is intended to provide general guidance. For specific guidance and technical support, contact your authorised Compac supplier, using the contact details in the Product Identification section.
- Only parts supplied by or approved by Compac may be used and no unauthorised modifications to the hardware of software may be made. The use of non-approved parts or modifications will void all warranties and approvals. The use of non-approved parts or modifications may also constitute a safety hazard.
- Information in this manual shall not be deemed a warranty, representation, or guarantee. For warranty provisions applicable to the Compac C5K processor, please refer to the warranty provided by the supplier.
- Unless otherwise noted, references to brand names, product names, or trademarks constitute the intellectual property of the owner thereof. Subject to your right to use the Compac C5K processor, Compac does not convey any right, title, or interest in its intellectual property, including and without limitation, its patents, copyrights, and know-how. 
- Every effort has been made to ensure the accuracy of this document. However, it may contain technical inaccuracies or typographical errors. Compac Industries Limited assumes no responsibility for and disclaims all liability of such inaccuracies, errors, or omissions in this publication.

<font size ="5">

**Validity**
<font size ="3">

This manual covers the following Compac products
- Compac Pay at Pump Module

Compac Industries Limited reserves the right to revise or change product specifications at any time.<BR>
This publication describes the state of the product at the time of publication and may not reflect the product at all times in the past or in the future.

**Manufactured by:**<BR>

The **Pay at Pump Module** is designed and manufactured by Compac Industries Limited<BR>
52 Walls Road, Penrose, Auckland 1061, New Zealand<BR>
P.O. Box 12-417, Penrose, Auckland 1641, New Zealand<BR>
Phone: + 64 9 579 2094<BR>
Fax: + 64 9 579 0635<BR>
Email: techsupport@compac.co.nz<BR>
www.compac.co.nz<BR>
Copyright ©2015 Compac Industries Limited, All Rights Reserved
<BR>
<BR>

# Table of Contents

<font size ="6">

[**Safety**](#safety)

<font size ="3">

<font size ="6">

[**Pre-installation**](#pre-installation)

<font size ="3">

[Zone requirements and Electrical Approvals](#zone-requirements-and-electrical-approvals)

[Static Electricity Precautions](#)

[Tools](#tools)

<font size ="6">

[**System architecture**](#system-architecture)

<font size ="3">

[System overview](#system-architecture)

<font size ="6">

[**Pay at Pump Module Installation**](#pay-at-pump-module-installation)

<font size ="3">

[**Mechanical Installation**](#mechanical-installation)

[Mounting the Pay at Pump Module on the Pump](#mounting-the-pay-at-pump-module-on-the-pump)

[**Electrical Installation**](#electrical-installation) 

[Connecting RS485 and 24V to the Pay at Pump Module ](#connecting-rs485-and-24v-to-the-pay-at-pump-module)

[Connecting Ethernet to the Pay at Pump Module](#connecting-ethernet-to-the-pay-at-pump-module)

[Pairing the Pumps to the Pay at Pump Module](#pairing-the-pumps-to-the-pay-at-pump-module)

<font size ="6">

[**OPT / PT1 setup**](#opt--pt1-setup) 

<font size ="3">

[Connecting the 24V in an OPT](#connecting-the-24v-in-an-opt)

[Connecting the 24V in a PT1](#connecting-the-24v-in-a-pt1)

[Installing the Fuses](#installing-the-fuses) 

[Installing the RS485 converter](#installing-the-rs485-converter) 

[Connecting the Pump comms to the OPT / PT1](#connecting-the-pump-comms-to-the-opt--pt1)

<font size ="6">

[**Servicing**](#servicing)

<font size ="3">

<font size ="6">

[**Maintenance**](#maintenance)

<font size ="3">

[Cleaning the Pay at Pump Module](#cleaning-the-pay-at-pump-module)

[Cleaning the Card Reader](#cleaning-the-card-reader)

[Cleaning the PIN Pad](#cleaning-the-pin-pad)

[Testing](#testing)

<font size ="6">

[**Troubleshooting**](#)

<font size ="3">

<font size ="6">

[**Spare Parts**](#spare-parts)

<font size ="3">

<BR>

# Safety

Please adhere to the following safety precautions at all times when working on the Compac Pay at Pump Module.<BR>
Failure to observe these safety precautions could result in damage to the Compac Pay at Pump Module, injury, or death.<BR>
Ensure that you read and understand all safety precautions before installing, servicing or operating the Compac Pay at Pump Module.

**PRECAUTIONS**

Always follow safe operating procedures, any national or local regulations and site specific instructions.<BR>

Make sure that the service area is thoroughly clean when servicing. Dust and dirt entering the components reduce the life span of the components and can affect operation.<BR>

Some components have sharp edges and corners. Wear gloves whenever practicable while working inside the cabinet.<BR>

<font size ="6">

**Site Safety**

<font size ="3">

Comply with all safe site regulations for the site you are working on and any additional instructions from the site manager.<BR>

Wear and use appropriate safety equipment such as safety boots, high visibility clothing, hard hat, gloves and barrier cream.<BR>

Cordon off the area you are working in using cones, barriers, caution tape etc.

**CAUTION**<BR>

When working near any flammable goods area, take all precautions to avoid all potential sources of ignition. This includes but is not limited to: Open flames, hot exhausts, welding flames or sparks, static electricity, non-intrinsically safe electrical equipment, use of mobile phones.<BR>

These instructions are to be used as a guide only and may not cover all situations. It is the responsibility of yourself and the site manager to take appropriate health and safety precautions.<BR>

<font size ="6">

**Electrical Safety**

<font size ="3">

**CAUTION**<BR>

Always turn off the power to the Compac Pay at Pump Module before commencing work.<BR>

Always take basic anti-static precautions when working on the electronics, i.e., wearing a wristband with an earth strap.

<BR>

# Zone requirements and Electrical Approvals

**Electrical Approvals**

**DANGER: 
the Compac Pay at Pump Module is NOT approved for installation in a hazardous area.<BR>
Please consult the site's zone drawings to find the exact positions of the hazardous areas for the particular site.**<BR>



For more information and guidelines on classifications of hazardous zones, please refer to AS/NZS 60079-10.1 (Classification of Areas – Explosive gas atmospheres)<BR>
These requirements do not apply to any specific site but are merely recommendations that will apply in most cases.<BR>

**Important Note:** The owner/installer must ensure that the installation complies with AS/NZS 3000, AS 1940, and any other applicable regulations.

# Static Electricity Precautions
Electronic components used are sensitive to static. Please take anti-static precautions.<BR>
An anti-static wrist strap should be worn and connected correctly when working on any electronic equipment. If an anti-static wrist strap is unavailable, or in an emergency, hold onto an earthed part of the pump/dispenser frame whilst working on the equipment. This is not a recommended alternative to wearing an anti-static wrist strap.<BR>

**NOTE:** *Compac Industries Limited reserves the right to refuse to accept any circuit boards returned, if proper anti-static precautions have not been taken.*

# Tools

Having all the correct tools will make installation, upgrade and repair procedures easy and minimise the risk of damage to components.
Before you arrive on site, make sure you have a minimum of all the tools listed here.

- 5.5mm nut driver
- 7mm nut driver
- 8mm nut driver
- T30 Torx drive bit or driver
- T10 Torx drive bit or driver
- Metric spanner set
- Metric 3/8" or 1/4" drive socket set
- 1/4" screwdriver bit holder
- 1/4" A/F spanner
- 6" adjustable spanner
- Flat blade screwdriver set (1.5 - 5mm blades)
- #0, #1, #2 Phillips screwdrivers
- #1, #2 Pozidriv screwdrivers
- Set of metric Allen (hex) keys
- Fine long nose pliers, side cutters & pliers
- Hacksaw
- Stanley knife or similar sharp blade
- Ruler
- Multimeter
- Laptop or smartphone with internet


# System architecture

# System overview

![image](20.3.0_PAP_system.png)


# Pay at Pump Module Installation

# Mechanical Installation

# Mounting the Pay at Pump Module on the Pump 



With reference to the following drawing:

1. Mark out and cut a rectanglar hole + 4x mounting holes in the Pump door panel

2. Mount the Pay at Pump Module using the locator fasteners and spacers as shown in the drawing which are supplied loose in a plastic bag with the Pay at Pump Module. 

![image](ASM0211A_OPT_PAY_AT_PUMP_MODULE_C5K_Flat_panel_Type.png)

<BR>

# Electrical Installation 

Scope of Electrical installation at the Pay at Pump Module is as follows :

1. Run RS485 + 24V cable from the OPT/PT1 to the first Pay at Pump Module and daisy chain to others

2. Run Ethernet cable from internet connection to the Pay at Pump Module

3. Connect the RS485 (including 24VDC power) cables <BR>

4. Connect the Internet cable <BR>

5. Pair the Pumps to the Pay at Pump Module 
<BR>

# Connecting RS485 and 24V to the Pay at Pump Module  

When the Pay at Pump Module arrives onsite, all internal wiring to the PINPad, Cardreader and Touch Screen and will already be connected.<BR>

RS485 and 24V Power (from the OPT/PT1) connections are made on the DIN rail<BR>
Refer to the PAY AT THE PUMP Module Terminal Rail Wiring Detail drawing below<BR>
Connect to **Incoming RS485 Wiring** *Installer to connect*<BR> 

**Notes:**<BR>
1.  *The RS485 + 24V cable daisy chains to the next Pay at Pump Module*<BR>
2. The BW-TSPAP-JMPR jumper link on the drawing will already be fitted by Compac 

![image](IN013-A.png)


# Connecting Ethernet to the Pay at Pump Module 

<BR>

Plug the CAT5 ethernet cable into the ETHERNET MODULE on the rear of the Touch Screen

# Pairing the Pumps to the Pay at Pump Module

To ensure that each Pay at Pump Module authorises the correct Hose/Pump number, they need to be paired together

When the system is first powered up, a prompt will appear on each Pay at Pump Module<BR>

1. Enter Passcode
2. Enter Pump number

Once the Pump number has been entered, it will be paired to that Pay at Pump Module

# OPT / PT1 setup 

The Pay at Pump Module works with both the current Compac PT1 and the earlier OPT
(The label on the side of the unit will confirm whether it is an OPT or a PT1)

The difference between the OPT and the PT1 is that the PT1 has a 24V Power Supply but the OPT only has a 12V Power Supply
On an OPT, it is necessary to instal a 12V to 24V Step up converter

# Connecting the 24V in an OPT

# Connecting the 24V in a PT1

# Installing the Fuses 

# Installing the RS485 converter 

# Connecting the Pump comms to the OPT / PT1

If it is an existing OPT/PT1, then the pumps will already be setup and working
If additional pumps are required to be set up, this must be done on CompacOnline.

# Servicing


# Maintenance

The Pay at Pump Module has no moving parts and therefore needs minimal maintenance. 

# Cleaning the Pay at Pump Module

The cabinet should be cleaned with a soft cloth and non-abrasive cleaner to remove dirt, grease, graffiti and unauthorised stickers.<BR>
All instruction and branding decals should be replaced if damaged or faded.<BR>

**NOTE:** *Do not use buckets of water, hoses or water blasters to clean the cabinet as water may enter and damage delicate components.* 

# Cleaning the Card Reader

The card reader should be swiped through with a cleaner card wet with cleaner fluid.<BR>
The card reader may need to be cleaned daily on dirty, dusty or wet sites.

# Cleaning the PIN Pad

The PIN pad should be cleaned to keep the printing legible. A soft dry rag should be used.<BR>
Do not use a rag wet with solvent or petrol as the PIN pad printing may be damaged. 

# Testing

Regular zero dollar tests with valid PINs and Cards should be undertaken to ensure that the unit is operating correctly.  


<BR>

# Troubleshooting

|Problem|Possible cause|Recommended action|
|-------|---------------|------------------|
|No Power/No Lights|No power entering  unit|Ensure that power is entering unit, check external fuses and switches
|                  |Faulty power supply|Replace the power supply
|Will not read cards|Debris on card or magnetic head|Clean card or card reader’s magnetic head using head cleaning kit.
|Pump Error on display|One of the linked pumps or dispensers has encountered an error.|Read the error message on the pump display to find out what is wrong.
|Pumps will not dispense fuel|Wrong pump number selected|Ensure pump number set in pumps matches pump number set in controller and also pump number written on the pump.
|                            |No fuel in tanks|Verify tanks have sufficient product 
|                            |                |Try another pump to verify. Contact pump service agent 
|                            |Pump fault	  |Have service agent check pumps
|Card Declined |Card not in Card records|Refer to CompacOnline
|Expired Card on display|Card has expired|Use a valid card
|Pump not communicating with the Gateway|Comms issue|Check operation of the Tx an Rx diagnostic LEDS on poth the pump and the CI533 Comms Board in the Gateway.
|                                       |Pump software issue|Ensure that the pump has the correct software version. 
|                                       |Pump not configured correctly| If the Pump is an old C4000 Futra that has been converted to Compac pump comms by upgrading the software, ensure that the Comms and Power Supply are also configured correctly for Pump Comms. Just updating the software may not be enough.                    |  	
		
<BR>


# Spare Parts

Use only original Compac supplied Spare Parts<BR>
Spare parts for the Compac Pay at Pump Module are as follows:

|Part number|Description
|-----------|-----------
|BA-CDRD-VMFS|SCR200F-VM AIO pay interface
|BA-PPAD-ABFS|F-SERIES SCR200 PINPAD
|BL-STM32H7-POE|7" TOUCH SCREEN COLOUR DSPLAY
|F-CONV-232-485|RS232 to RS485 Converter

![image](2.4.1_PAP_spare_parts.png)















	 	


