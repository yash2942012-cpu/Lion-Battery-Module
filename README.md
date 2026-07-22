# Lion-Battery-Module
<img width="1983" height="793" alt="LION BATTERY BANNER" src="https://github.com/user-attachments/assets/e6e0eac0-8337-42bc-8028-e2434a452cea" />

This is a tiny module to power your hardware projects. It has li ion battery holder, a charging module and a boost converter to obtain Voltages upto 5V, 9V, 12V, 15V and 20V.

Don't fry your boards with it!

## Technical Specs
 - Charging module-TP4056
 - Boost Converter-MT3608
 - Protection-DW01A + FS8205A
 - USB C for charging

<img width="1075" height="452" alt="Screenshot from 2026-07-17 19-46-23" src="https://github.com/user-attachments/assets/c1302591-8c1a-4557-8975-9cabdda59772" />
YOU CAN ALSO DOWNLOAD THE GERBER, CPL AND BOM FILE IN .zip FOR DIRECT PCB MANUFACTURING!

## HOW TO USE
 - Use a jumper cap to short the FEEDBACK and 5V-20V pin in the P1 Headers
 - Use the SPDT switch to ON and OFF the Voltage supply
 - Use the 3 pin Male headers to use voltage there are two GND indicated with - and a VOUT pin indicated with +

 - Ensure you have put the battries in!

 - WARNING! Don't short more than one jumper at a time this may fry the MT3608

## Design

## SCHEMATIC
<img width="1169" height="827" alt="Schematic_Lion-Battery-Module_2026-07-17" src="https://github.com/user-attachments/assets/a668ed4e-9201-408d-a2c6-255fadb551a5" />

## PCB LAYOUT
<img width="1227" height="511" alt="Screenshot from 2026-07-17 19-49-49" src="https://github.com/user-attachments/assets/ec4ec4a3-6794-4b79-aacd-f5c64de3f674" />

## Top Layer
<img width="1227" height="511" alt="Screenshot from 2026-07-17 19-50-37" src="https://github.com/user-attachments/assets/51730dd4-e24b-4f9a-ba87-3ce907844638" />

## Bottom Layer
<img width="1227" height="511" alt="Screenshot from 2026-07-17 19-50-46" src="https://github.com/user-attachments/assets/b9876c5f-8e2d-49e8-ab92-bd4c1957e1e2" />

## BOM

|LCSC Part ID   |Quantity	  |Price       |link
|---------------|-----------|------------|-----------------------------------------------------------------------------------------------------------------------|
|"C48601057"	   |"1"	       |"0.165"     |https://item.szlcsc.com/datasheet/SS12D06G5/50871453.html                                                              |
|"C6937126"	    |"1" 		     |"1.829"     |https://atta.szlcsc.com/upload/public/pdf/source/20230625/4623181BB33816751543B6366072761C.pdf                         |
|"C19702"	      |"2"			     |"0.041"		   |https://item.szlcsc.com/362304.html                                                                                    |
|"C14663"       |"1"		      |"0.02" 		   |https://item.szlcsc.com/362304.html                                                                                    |
|"C602037"      |"2"		      |"0.35" 	    |https://item.szlcsc.com/373011.html                                                                                    |
|"C108836"      |"1"	       |"0.048"     |https://item.szlcsc.com/117369.html                                                                                    |
|"C49257"       |"1"  	     |"0.027"		   |https://item.szlcsc.com/50265.html                                                                                     |
|"C57269"       |"1"		      |"0.09" 	    |https://item.szlcsc.com/109498.html                                                                                    |
|"C84256"       |"1" 	      |"0.013"		   |https://item.szlcsc.com/255094.html                                                                                    |
|"C2297"        |"1"		      |"0.016"		   |https://item.szlcsc.com/88042.html                                                                                     |
|"C5665"	       |"1"	       |"0.097"		   |https://item.szlcsc.com/6118.html                                                                                      |
|"C16052"       |"1"        |"0.187"     |https://item.szlcsc.com/109288.html                                                                                    |
|"C23186"       |"2"        |"0.009"     |https://www.mouser.in/datasheet/2/447/PYu_RT_1_to_0_01_RoHS_L_11-1669912.pdf                                           |
|"C22765"       |"1"        |"0.008"     |https://www.mouser.in/datasheet/2/447/PYu_RT_1_to_0_01_RoHS_L_11-1669912.pdf                                           |
|"C21190"       |"3"        |"0.097"     |https://www.mouser.in/datasheet/2/447/PYu_RT_1_to_0_01_RoHS_L_11-1669912.pdf                                           |
|"C22975"       |"1"        |"0.002"     |https://www.mouser.in/datasheet/2/447/PYu_RT_1_to_0_01_RoHS_L_11-1669912.pdf                                           |
|"C2889384"     |"1"        |"0.008"     |https://www.mouser.in/datasheet/2/447/PYu_RT_1_to_0_01_RoHS_L_11-1669912.pdf                                           |
|"C22874"       |"1"        |"0.001"     |https://www.mouser.in/datasheet/2/447/PYu_RT_1_to_0_01_RoHS_L_11-1669912.pdf                                           |
|"C22989"       |"1"        |"0.002"     |https://www.mouser.in/datasheet/2/447/PYu_RT_1_to_0_01_RoHS_L_11-1669912.pdf                                           |
|"C23034"       |"1"        |"0.003"     |https://www.mouser.in/datasheet/2/447/PYu_RT_1_to_0_01_RoHS_L_11-1669912.pdf                                           |
|"C23061"       |"1"        |"0.002"     |https://www.mouser.in/datasheet/2/447/PYu_RT_1_to_0_01_RoHS_L_11-1669912.pdf                                           |
|"C14891"       |"1"        |"0.003"     |https://www.mouser.in/datasheet/2/447/PYu_RT_1_to_0_01_RoHS_L_11-1669912.pdf                                           |
|"C382139"      |"1"        |"0.002"     |https://www.mornsun.cn/html/pdf/SCM1501B.html                                                                          |
|"C841289"      |"1"        |"0.119"     |https://item.szlcsc.com/169042.html                                                                                    |
|"C84817"       |"1"        |"0.13"      |https://item.szlcsc.com/169042.html                                                                                    |
|"C165948"      |"1"        |"0.13"      |https://item.szlcsc.com/datasheet/TYPE-C-31-M-12/177331.html                                                           |
