# Mainboard ST862D-P1
<img src="https://github.com/4Source/ST-862D_Mod/blob/master/doc/schematic/ST862D-P1/ST862D-P1_original_schematic.jpg" alt="Schematic ST862D-P1" width="100%">

[Schematic ST862-P1](https://github.com/4Source/ST-862D_Mod/blob/master/doc/schematic/ST862D-P1/ST862D-P1_original_schematic.pdf)

## Connections
### J1 AC-OUT
| Pin | Net        | Description                    |
|-----|------------|--------------------------------|
| 1   | AC_N       | Neutral                        |
| 2   | NC         | Not Connected                  |
| 3   | AC_L       | Phase                          |

***

### J2 AC-IN
| Pin | Net        | Description                    |
|-----|------------|--------------------------------|
| 1   | SW_N       | Switched neutral               |
| 2   | NC         | Not Connected                  |
| 3   | SW_L       | Switched phase                 |

## Parts
### L2
Value: ?
| Pin | Net        | Description                    |
|-----|------------|--------------------------------|
| 1   | AC_N       |                                |
| 2   | SW_N       |                                |
| 3   | SW_L       |                                |
| 4   | AC_L       |                                |

***

### R22
Value: ?
| Pin | Net        | Description                    |
|-----|------------|--------------------------------|
| 1   | SW_N       |                                |
| 2   | R22_R23    |                                |

***

### R23
Value: ?
| Pin | Net        | Description                    |
|-----|------------|--------------------------------|
| 1   | SW_L       |                                |
| 2   | R22_R23    |                                |

***

### RV1
Value: ?
| Pin | Net        | Description                    |
|-----|------------|--------------------------------|
| 1   | SW_N       |                                |
| 2   | SW_L       |                                |

***

### XC3
Value: 1uF
| Pin | Net        | Description                    |
|-----|------------|--------------------------------|
| 1   | SW_N       |                                |
| 2   | SW_L       |                                |

***

### XC4
Value: 1uF
| Pin | Net        | Description                    |
|-----|------------|--------------------------------|
| 1   | AC_N       |                                |
| 2   | AC_L       |                                |

***

### YC1
Value: ?
| Pin | Net        | Description                    |
|-----|------------|--------------------------------|
| 1   | AC_N       |                                |
| 2   | EARTH      |                                |

***

### YC5
Value: ?
| Pin | Net        | Description                    |
|-----|------------|--------------------------------|
| 1   | AC_L       |                                |
| 2   | EARTH      |                                |

# Mainboard ST862D-P2
<img src="https://github.com/4Source/ST-862D_Mod/blob/master/doc/schematic/ST862D-P2/ST862D-P2_original_schematic.jpg" alt="Schematic ST862D-P2" width="100%">

[Schematic ST862-P2](https://github.com/4Source/ST-862D_Mod/blob/master/doc/schematic/ST862D-P2/ST862D-P2_original_schematic.pdf)

## Connections
### J1 ?
| Pin | Net        | Description                    |
|-----|------------|--------------------------------|
| 1   | GND        |                                |
| 2   | SWDAT      |                                |
| 3   | SWCLK      |                                |
| 4   | NC         |                                |
| 5   | NRST       |                                |
| 6   | +3.3V      |                                |

***

### J2 AC9V*2
| Pin | Net        | Description                    |
|-----|------------|--------------------------------|
| 1   | ?          |                                |
| 2   | ?          |                                |
| 3   | ?          |                                |

***

### J3 MOTOR
| Pin | Net        | Description                    |
|-----|------------|--------------------------------|
| 1   | ?          |                                |
| 2   | ?          |                                |
| 3   | ?          |                                |
| 4   | ?          |                                |

***

### J4 AC24V
| Pin | Net        | Description                    |
|-----|------------|--------------------------------|
| 1   | ?          |                                |
| 2   | ?          |                                |

***

### J5 ?
| Pin | Net        | Description                    |
|-----|------------|--------------------------------|
| 1   | +3.3V      |                                |
| 2   | TX         |                                |
| 3   | RX         |                                |
| 4   | GND        |                                |
| 5   | NRST       |                                |
| 6   | BOOT0      |                                |

***

### J6 TRANS
| Pin | Net        | Description                    |
|-----|------------|--------------------------------|
| 1   | ?          |                                |
| 2   | ?          |                                |

***

### J7 AC
| Pin | Net        | Description                    |
|-----|------------|--------------------------------|
| 1   | ?          |                                |
| 2   | ?          |                                |

***

### J8 HEAT
| Pin | Net        | Description                    |
|-----|------------|--------------------------------|
| 1   | ?          |                                |
| 2   | ?          |                                |

***

### J9 HAND2
| Pin | Net        | Description                    |
|-----|------------|--------------------------------|
| 1   | ?          |                                |
| 2   | ?          |                                |

***

### J10 HAND1
| Pin | Net        | Description                    |
|-----|------------|--------------------------------|
| 1   | ?          |                                |
| 2   | ?          |                                |
| 3   | ?          |                                |
| 4   | ?          |                                |

***

### J15 AC7V
| Pin | Net        | Description                    |
|-----|------------|--------------------------------|
| 1   | ?          |                                |
| 2   | ?          |                                |

## Parts
### U5 Microcontroller 
Value: Artery AT32F421C8T7

Package: LQFP48 7 x 7 mm
| Pin | Net        | Description                    |
|-----|------------|--------------------------------|
|     |            |                                |

#### Specifications
- ARM® Cortex®-M4 core
- 32-bit RISC processor
- CPU frequency 120MHz
- Flash 64KBytes
- SRAM 16KBytes

#### Links
- [Manufacturer](https://www.arterytek.com/en/product/AT32F421.jsp)
- [Datasheet](https://github.com/4Source/ST-862D_Mod/blob/master/doc/datasheet/AT32F421_Datasheet-EN.pdf) ([original](https://www.arterytek.com/download/DS/DS_AT32F421_V2.01_EN.pdf))
- [Reference Manual](https://github.com/4Source/ST-862D_Mod/blob/master/doc/datasheet/AT32F421_Reference_Manual-EN.pdf) ([original](https://www.arterytek.com/download/RM/RM_AT32F421_EN_V2.02.pdf))
- [Security Library (sLib)](https://www.arterytek.com/download/APNOTE/AN0071_AT32F421_Security_Library_Application_Note_EN_V2.0.0.pdf)
- [Artery Firmware Library](https://github.com/ArteryTek/AT32F421_Firmware_Library)

***

### S1 Button 1
Value: Push Button
| Pin | Net        | Description                    |
|-----|------------|--------------------------------|
| 1,2 | GND        |                                |
| 3,4 | ?          |                                |

***

### S2 Button 2
Value: Push Button
| Pin | Net        | Description                    |
|-----|------------|--------------------------------|
| 1,2 | GND        |                                |
| 3,4 | ?          |                                |

***

### S3 Button 3
Value: Push Button
| Pin | Net        | Description                    |
|-----|------------|--------------------------------|
| 1,2 | GND        |                                |
| 3,4 | ?          |                                |

***

### S4 Button Air Down
Value: Push Button
| Pin | Net        | Description                    |
|-----|------------|--------------------------------|
| 1,2 | GND        |                                |
| 3,4 | ?          |                                |

***

### S5 Button Air Up
Value: Push Button
| Pin | Net        | Description                    |
|-----|------------|--------------------------------|
| 1,2 | GND        |                                |
| 3,4 | ?          |                                |

***

### S6 Button Temp Down
Value: Push Button
| Pin | Net        | Description                    |
|-----|------------|--------------------------------|
| 1,2 | GND        |                                |
| 3,4 | ?          |                                |

***

### S7 Button Temp Up
Value: Push Button
| Pin | Net        | Description                    |
|-----|------------|--------------------------------|
| 1,2 | GND        |                                |
| 3,4 | ?          |                                |

***


