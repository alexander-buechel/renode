<!-- Chapter: 17.0 Electrical Characteristics | pages 143-150 -->

**ENC424J600/624J600** 

## **17.0 ELECTRICAL CHARACTERISTICS** 

### **Absolute Maximum Ratings** 

|Storage temperature ...............................................................................................................................-65°C to +150°C|
|---|
|Ambient temperature under bias.............................................................................................-40°C to +85°C (Industrial)|
|Voltage on VDD, VDDOSC, VDDPLL, VDDRXand VDDTX, with respect to VSS................................................. -0.3V to 4.0V|
|Voltage on any digital pin, with respect to VSS............................................................................................. -0.3V to 6.0V|
|Voltage on OSC1 and RBIAS analog pins, with respect to VSS.........................................................-0.3V to VDD+ 0.3V|
|Voltage on TPIN+/- and TPOUT+/-, with respect to VSS.............................................................................. -0.3V to 5.0V|
|Voltage on VCAP, with respect to all VSSpins**(Note 1)**................................................................................ -0.3V to 2.0V|
|ESD protection on all pins..........................................................................................................................................2 kV|
|Current sourced or sunk by any digital output pin...................................................................................................25 mA|
|Current out of all VSSpins.....................................................................................................................................420 mA|
|Current into all VDDpins........................................................................................................................................300 mA|



**Note 1:** VCAP is not designed to supply an external load. No external voltage should be applied to this pin. 

† **Notice:** Stresses above those listed under “Maximum Ratings” may cause permanent damage to the device. This is a stress rating only and functional operation of the device at those or any other conditions above those indicated in the operational listings of this specification is not implied. Exposure to maximum rating conditions for extended periods may affect device reliability. 

DS39935C-page 141 

 2010 Microchip Technology Inc. 

# **ENC424J600/624J600** 

### **17.1 DC Characteristics: ENC424J600/624J600** 

#### **TABLE 17-1: THERMAL OPERATING CONDITIONS** 

|**Rating**|**Symbol**|**Min**|**Typ**|**Max**|**Unit**|
|---|---|---|---|---|---|
|ENC424J600/624J600:<br>Operating Junction Temperature Range<br>OperatingAmbient Temperature Range|TJ<br>TA|-40<br>-40|—<br>—|+125<br>+85|°C<br>°C|
|Power Dissipation:<br>Internal Chip Power Dissipation:<br>PINT= VDDx (IDD–IOH)<br>I/O Pin Power Dissipation:<br>PI/O=({VDD– VOH} x IOH) +(VOLx IOL) + ((VTPOUT+ +<br>VTPOUT-)/2 x ITXCT)|PD||PINT+ PI/O||W|
|Maximum Allowed Power Dissipation|PDMAX||(TJ– TA)/JA||W|



#### **TABLE 17-2: THERMAL PACKAGING CHARACTERISTICS** 

|**Characteristic**|**Symbol**|**Typ**|**Max**|**Unit**|**Notes**|
|---|---|---|---|---|---|
|Package Thermal Resistance, 44-Pin QFN(8x8x1 mm)|JA|28|—|°C/W|**(Note 1)**|
|Package Thermal Resistance, 44-Pin TQFP(10x10x1 mm)|JA|49.8|—|°C/W|**(Note 1)**|
|Package Thermal Resistance, 64-Pin TQFP(10x10x1 mm)|JA|47|—|°C/W|**(Note 1)**|



**Note 1:** Junction to ambient thermal resistance, Theta-JA (JA) numbers are achieved by package simulations. 

DS39935C-page 142 

 2010 Microchip Technology Inc. 

**ENC424J600/624J600** 

#### **TABLE 17-3: DC CHARACTERISTICS: ENC424J600/624J600 (INDUSTRIAL)** 

|**DC CHA**<br>|**RACTER**<br>|**ISTICS**|**Standard**<br>-40°CTA|**Operat**<br> 85°C|**ing Condi**<br>, 3.0VV|**tions:**<br>DD 3.6|V (Industrial)|
|---|---|---|---|---|---|---|---|
|**Param.**<br>**No.**|<br>**Sym**|**Characteristic**|**Min**|**Typ**|**Max**|**Units**|**Conditions**|
|D001|VDD|**Supply Voltage**|3.0|3.3|3.6|V||
|D002|VPOR|**VDD Start Voltage**to Ensure Internal<br>Power-on Reset Signal|1.75|—|1.95|V||
|D003|SVDD|**VDD Rise Rate**to Ensure Internal<br>Power-on Reset Signal|0.05|—|—|V/ms||
|D004|VIH|**Input High Voltage**<br>Digital Input Pins|0.6 VDD|—|5.5|V<br>V||
|D005||OSC1 Pin|0.7 VDD|—|VDD|V||
|D006|VIL|**Input Low Voltage**<br>Digital Input Pins|VSS|—|0.2 VDD|V||
|D007||OSC1 Pin|VSS|—|0.2 VDD|V||
||VOH|**Output High Voltage**<br>All Digital Output Pins|2.4|—|VDD|V|IOH= -8mA|
||VOL|**Output Low Voltage**<br>All Digital Output Pins|VSS|—|0.4|V|IOL= 8mA|
||IWPU|**Weak Pull-up Current**|-150|-260|-400|A|VDD= 3.3V,<br>VPIN= VSS|
||IWPD|**Weak Pull-Down Current**|28|56|112|A|VDD= 3.3V,<br>VPIN= VDD|
||IIL|**Input Leakage Current**<br>Digital Input Pins|—|—|±1|A|VSS VPIN VDD|
|||OSC1 Pin|—|—|±150|A|VSS VPIN VDD|
||IDD|**Supply Current**<br>Not Linked|—|74|—|mA|**(Note 1)**|
|||100Base-TX Linked, Idle|—|96|—|mA|**(Note 1)**|
|||100Base-TX Linked, Maximum TX<br>Utilization|—|96|117|mA|**(Note 1)**|
|||10Base-T Linked, Idle|—|82|—|mA|**(Note 1)**|
|||10Base-T Linked, Maximum TX<br>Utilization|—|82|103|mA|**(Note 1)**|
||ICT|**Cryptographic Module Current**|—|40|—|mA|EIR<15> =`1`|
||ITXCT|**TX Transformer Center Tap Current**<br>Not Linked|—|1|—|mA||
|||100Base-TX Linked|—|30|—|mA||
|||10Base-T Linked|—|80|—|mA||



**Note 1:** Excludes TX transformer center tap and LEDA/LEDB currents; cryptographic engine module disabled (EIR<15> = `0` ). 

- **2:** Cryptographic engine module disabled (EIR<15> = `0` ), auto-negotiation disabled (PHCON1<12> = `0` ) and Ethernet disabled (ECON2<15> = `0` ). 

- **3:** Measured across 100Ω termination on cable side of transformer. 

DS39935C-page 143 

 2010 Microchip Technology Inc. 

# **ENC424J600/624J600** 

#### **TABLE 17-3: DC CHARACTERISTICS: ENC424J600/624J600 (INDUSTRIAL) (CONTINUED)** 

|**DC CHA**|**RACTER**|**ISTICS**|**Standard**<br>-40°CT|**Operati**<br> A 85°C,|**ng Cond**<br>3.0VV|**itions:**<br> DD 3.6|V (Industrial)|
|---|---|---|---|---|---|---|---|
|**Param**||||||||
|**.**<br>**No.**|**Sym**|**Characteristic**|**Min**|**Typ**|**Max**|**Units**|**Conditions**|
||IPD|**Power-Down Current**<sup>**(2)**</sup><br>Energy Detect Power-Down<br>Sleep|—<br>—|29.2<br>23.8|34<br>28|mA<br>mA|PHCON2<13> =`1`<br>PHCON1<11> =`1`|
||VTPOUT|**Peak Differential Output Voltage**<br>100Base-TX<br>10Base-T|0.95<br>2.2|1.00<br>2.5|1.05<br>2.8|V<br>V<br>V|**(Note 3)**<br>**(Note 3)**|
||VSQ|**10Base-T RX Differential Squelch**<br>**Threshold**|160|300|585|mV||



- **Note 1:** Excludes TX transformer center tap and LEDA/LEDB currents; cryptographic engine module disabled (EIR<15> = `0` ). 

   - **2:** Cryptographic engine module disabled (EIR<15> = `0` ), auto-negotiation disabled (PHCON1<12> = `0` ) and Ethernet disabled (ECON2<15> = `0` ). 

   - **3:** Measured across 100Ω termination on cable side of transformer. 

#### **TABLE 17-4: INTERNAL VOLTAGE REGULATOR SPECIFICATIONS** 

|**Operating Conditions:**-40°C < TA< +85<br>**Param**|°C (unle|ss otherwis|e stated)||||
|---|---|---|---|---|---|---|
|**No.**<br>**Symbol**<br>**Characteristi**|**cs**|**Min**|**Typ**|**Max**|**Units**|**Comments**|
|VRGOUT<br>Regulator Output Vo|ltage|1.62|1.80|1.98|V||
|**TABLE 17-5:**<br>**REQUIREMENTS FO**<br>CEFC<br>External Filter Capac<br>Value<br>|**R EXTE**<br>itor<br>|**RNAL M**<br>4.7<br>|**AGNETI**<br>10<br>|**CS**<br>—<br>|F|Capacitor must have low<br>series resistance(< 3<br>|
|**Parameter**|**Min**|**Norm**|**Max**|**Units**||**Conditions**|
|RX Transformer Turns Ratio|—|1:1|—|—|||
|TX Transformer Turns Ratio|—|1:1|—|—|Tran|sformer Center Tap = 3.3V|
|Insertion Loss|—|—|1.1|dB|||
|PrimaryInductance|350|—|—|H|8 mA|bias|
|Transformer Isolation|—|1.5|—|kV|||
|Differential to Common-Mode Rejection|40|—|—|dB|0.1 to|10 MHz|
|Return Loss|-16|—|—|dB|||



DS39935C-page 144 

 2010 Microchip Technology Inc. 

**ENC424J600/624J600** 

### **17.2 AC Characteristics: ENC424J600/624J600 (Industrial)** 

**AC CHARACTERISTICS** 

**Standard Operating Conditions** -40°C TA +85°C, 3.00V VDD 3.60V (Industrial) 

#### **TABLE 17-6: OSCILLATOR TIMING CHARACTERISTICS** 

|**Param.**<br>**No.**|**Sym**|**Characteristic**|**Min**|**Max**|**Units**|**Conditions**|
|---|---|---|---|---|---|---|
||FOSC|Clock In Frequency|25|25|MHz||
||TOSC|Clock In Period|40|40|ns||
||TDUTY|Duty Cycle<br>(external clock input)|40|60|%||
||f|Clock FrequencyError|—|50|ppm||



#### **TABLE 17-7: CLKOUT PIN TIMING SPECIFICATIONS** 

|**Param.**<br>**No.**|**Sym**|**Characteristic**|**Min**|**Typ**|**Max**|**Units**|**Conditions**|
|---|---|---|---|---|---|---|---|
||FCLKOUT|CLKOUT Frequency|DC|—|33.3|MHz||
||TDUTY|CLKOUT Duty Cycle|40|50|60|%|All prescaler settings except<br>divide by12.5|
||||37.5|47.5|57.5|%|Divide by12.5prescaler|



#### **TABLE 17-8: CLKOUT PIN AC CHARACTERISTICS** 

|**Param.**<br>**No.**|**Sym**|**Characteristic**|**Min**|**Max**|**Units**|**Conditions**|
|---|---|---|---|---|---|---|
||trCLKOUT|CLKOUT Pin Rise Time|—|3|ns|**(Note 1)**|
||tfCLKOUT|CLKOUT Pin Fall Time|—|4|ns|**(Note 1)**|
||CLKOUT|CLKOUT Stability (jitter)|—|±0.25|%||



**Note 1:** Measured from 0.1 VDD to 0.9 VDD with a load of 10 pF. 

DS39935C-page 145 

 2010 Microchip Technology Inc. 

# **ENC424J600/624J600** 

#### **FIGURE 17-1: SPI INPUT TIMING** 



<!-- Start of picture text -->
TCSD<br>1/FSCK<br>CS<br>T CSS TCSH<br>SCK<br>TSU THD<br>SI MSb In LSb In<br>SO High-Impedance<br><!-- End of picture text -->

#### **FIGURE 17-2: SPI OUTPUT TIMING** 



<!-- Start of picture text -->
CS<br>1/FSCK<br>SCK<br>TV TV TDIS<br>SO<br>MSb Out LSb Out<br>Don’t Care<br>SI LSb In<br><!-- End of picture text -->

#### **TABLE 17-9: SPI INTERFACE AC CHARACTERISTICS** 

|**Sym**|**Characteristic**|**Min**|**Typ**|**Max**|**Units**|**Conditions**|
|---|---|---|---|---|---|---|
|FSCK|SPI Clock Frequency|DC|—|14|MHz||
|TDUTY|SCK DutyCycle|45|—|55|%||
|TCSS|CS<br>SetupTime|50|—|—|ns||
|TCSH|CS<br>Hold Time|50|—|—|ns||
|TCSD|CS<br>Disable Time|20|—|—|ns||
|TSU|Data Setup Time|10|—|—|ns||
|THD|Data Hold Time|10|—|—|ns||
|TV|Output Valid from Clock Low|—|—|10|ns|Load on SOpin = 30pF|
|TDIS|Output Disable Time|—|—|10|ns|Load on SO pin = 30 pF|





DS39935C-page 146 

 2010 Microchip Technology Inc. 

**ENC424J600/624J600** 

#### **TABLE 17-10: PSP INTERFACE TIMING SPECIFICATIONS** 

|**Sym**|**Characteristic**|**Min**|**Typ**|**Max**|**Units**|**Comments**|
|---|---|---|---|---|---|---|
|TPSP1|CS, Address, R/W<br>Setup Time|1|—|—|ns||
|TPSP2|RD, EN, BxSEL to Data Valid|—|—|75|ns||
|TPSP3|Data Output Hold Time|0|—|3|ns||
|TPSP4|RD, EN, BxSEL Deassertion<br>Time|4.5|—|—|ns||
|TPSP5|CS, R/W<br>Setup Time|3.5|—|—|ns||
|TPSP6|Address Setup Time|3.5|—|—|ns||
|TPSP7|Data Setup Time|3.5|—|—|ns||
|TPSP8|WR, WRL, WRH, EN, BxSEL<br>Assertion Time|6.5|—|—|ns||
|TPSP9|Address Hold Time|1|—|—|ns||
|TPSP10|Data Input Hold Time|1|—|—|ns||
|TPSP11|WR, WRL, WRH, EN, BxSEL|4.5|—|—|ns|SFR access|
||Deassertion Time|40|—|—|ns|SRAM access|
|TPSP12|CS, Address Setup Time|6.5|—|—|ns||
|TPSP13|AL Assertion Time|6.5|—|—|ns||
|TPSP14|Address Hold Time|1|—|—|ns||
|TPSP15|AL Deassertion Time|4|—|—|ns||



DS39935C-page 147 

 2010 Microchip Technology Inc. 

**ENC424J600/624J600** 

#### **NOTES:** 

DS39935C-page 148 

 2010 Microchip Technology Inc. 

