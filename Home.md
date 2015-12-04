## Lambo-1: a small experimental single-ended vacuum tube amplifier
All the relevant information about this project is collected here.

### Intro
...

### Recycled parts (from old vacuum tube equipment)
* Power transformer: BV-2006-53, from Grundig TK14L. Output is 240VAC.
* Output transformer: BV-xxxx-xx, from Grundig TK14L. Pri 7kOhm. Sec 5 Ohm.
* Speaker: LSB-xxx, "full-range", 5 Ohm, 2 Watts. Unknown sensitivity, but most probably very low.
* ECL86 from Siemens, recovered from an old radio device. Low emission: 24mA

## Design
...

### Solid-state PSU
The first edition of the power supply is made with solid state "fast" diodes.
Reservoir capacitor is 100µF with 1MΩ bleed resistor. It provides 300VDC after rectification and 260-265VDC after loaded with the end stage.
References: 
* http://www.valvewizard.co.uk/psu.html
* http://www.valvewizard.co.uk/bridge.html


### Audio circuit
The tube used for this project is ECL86 (6GW8) - a triode-pentode in a single glass.
* ECL86 Philips datasheet: http://www.r-type.org/pdfs/ecl86.pdf


### Other considerations and references
* Heaters and hum: http://www.valvewizard.co.uk/heater.html
* Triodes with local negative feedback: http://www.valvewizard.co.uk/localfeedback.html


## Partlist
...

### PSU
* 4x BYV26E: http://www.produktinfo.conrad.com/datenblaetter/550000-574999/564960-da-01-en-DIODE_AVALANCHE_100_BYV26E_TR_SOD_57_VIS.pdf
* 1x Nichicon LGU2W101MELA: http://www.produktinfo.conrad.com/datenblaetter/425000-449999/446482-da-01-en-LARGE_CAN_ELKO_GU_100UF_450_V.pdf

### Audio
* 1x Noval B9A 9-pin.
...

## Construction
...