# Lion-Battery-Module

This I a tiny module to power your hardware projects. It has li ion battery holder, a charging module and a boost converter to obtain Voltages upto 5V, 9V, 12V, 15V and 20V.

Don't fry your boards with it!

## Technical Specs
 - Charging module-TP4056
 - Boost Converter-MT3608
 - Protection-DW01A + FS8205A
 - USB C for charging

<img width="1075" height="452" alt="Screenshot from 2026-07-17 19-46-23" src="https://github.com/user-attachments/assets/c1302591-8c1a-4557-8975-9cabdda59772" />

## HOW TO USE
 - Use a jumper cap to short the FEEDBACK and VOUT pin in the P1 Headers
 - Only short one at a time otherwise it will give an unexpected Voltage
 - Use the SPDT switch to ON and OFF the Voltage supply
 - Use the 3 pin Male headers to use voltage there are two GND indicated with - and a VOUT pin indicated with +

 - Ensure you have put the battries in!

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

|Part ID	       |Quantity	  |Price       |link
|---------------|-----------|------------|-----------------------------------------------------------------------------------------------------------------------|
|"C48601057"	  |"1"	      |"0.165"     |"https://atta.szlcsc.com/upload/public/pdf/source/20230523/03CC7987750CEF13E6E106534A09418D.pdf"	                     |
|"C6937126"	    |"1" 		    |"1.829"     |"https://item.szlcsc.com/373011.html"                                                                                  |
|"C19702"	      |"2"			  |"0.041"		 |"https://item.szlcsc.com/2782346.html"                                                                                 |
|"C14663"       |"1"		    |"0.02" 		 |"https://item.szlcsc.com/362304.html"                                                                                  |
|"C602037"      |"2"		    |"0.35" 	   |"https://item.szlcsc.com/15869.html"                                                                                   |
|"C108836"      |"1"	      |"0.048"     |"https://item.szlcsc.com/373011.html"                                                                                  |
|"C49257"       |"1"  	    |"0.027"		 |"https://img.jlc.com/pdf/applypastecomponent/2021-12-20/798399F/6e73fe4a6e1849e6a80262d2cddfa76e/2.PDF"                |
|"C57269"       |"1"		    |"0.09" 	   |"https://item.szlcsc.com/698534.html"                                                                                  |
|"C84256"       |"1" 	      |"0.013"		 |"https://item.szlcsc.com/datasheet/TYPE-C-31-M-12/177331.html"                                                         |
|"C2297"        |"1"		    |"0.016"		 |"https://item.szlcsc.com/323315.html"                                                                                  |
|"C5665"	      |"1"	      |"0.097"		 |"https://item.szlcsc.com/323315.html"                                                                                  |
|"C16052"       |"1"        |"0.187"                                                                                                                                     |
|"C23186"       |"2"        |"0.009"                                                                                                                                     |
|"C22765"       |"1"        |"0.008"                                                                                                                                    |
|"C21190"       |"3"        |"0.097"                                                                                                                                     |
|"C22975"       |"1"        |"0.097"                                                                                                                                       
|"C2889384"     |"1"        |"0.097"
|"C22874"       |"1"        |"0.097"
|"C22989"       |"1"        |"0.097"
|"C23034"       |"1"        |"0.097"
|"C23061"       |"1"        |"0.097"
|"C14891"       |"1"        |"0.097"
|"C382139"      |"1"        |"0.097"
|"C841289"      |"1"        |"0.097"
|"C84817"       |"1"        |"0.097"
|"C165948"      |"1"        |"0.097"
