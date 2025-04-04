### **Parts:**

##### MCU: STM32H573RIT6
##### IMU: LSM6DSOTR
##### High G IMU: H3LIS100DLTR
##### NAND Flash: MT29F1G08ABAEAWP_E
##### GPS: MAX-M8W-0
##### USB-C: USB4135-GF-A
##### ST-Link V3: STLINK-V3SET
##### Crystal Oscillator: TXETDDSANF-16


### LSM6DSOTR:
1. SDO/SA0-----GND (For SA0, I2C).
2. SDx-----------GND
3. SCx-----------GND
4. INT1----------LSM_INT1 (PB15(36))
5. VDDIO--------3.3V
6. GND----------GND
7. GND----------GND
8. VDD----------3.3V
9. INT2----------LSM_INT2 (PB14(35))
10. OCS_Aux----Unconnected
11. SDO_Aux----Unconnected
12. CS-----------3.3V (Enable I2C)
13. SCL----------I2C1_SCL (PB8(61))
14. SDA---------I2C1_SDA (PB7(57))

### H3LIS100DLTR:
1. Vdd_IO--------3.3V
2. NC------------NC
3. NC------------Nc
4. SCL------------I2C1_SCL (PB8(61))
5. GND----------GND
6. SDA-----------I2C1_SDA (PB7(57))
7. SDO/SA0-----GND (For SA0, I2C). 
8. CS------------3.3V (Enable I2C)
9. INT2----------H3_INT2 (PB12(33))
10. Reserved----Reserved
11. INT1---------H3_INT1 (PB13(34))
12. GND---------GND
13. GND---------GND
14. Vdd-----------3.3V
15. Reserved-----Reserved
16. GND----------GND

### W25N01GVZEIG:

1. CS----------W25 CS (PB6(58))
2. DO (IO1)---MISO (PA6(22))
3. WP (IO2)---M25 Write Protect (PC4(24))
4. GND--------GND
5. DI (IO0)-----MOSI (PA7(23))
6. CLK---------SCK (PA5(21))
7. Hold (IO3)--W25 Hold (PC5(25))
8. VCC---------3.3V
### MAX-M8W-0:
1. GND------------GND
2. TXD-------------MAX_USART2_RX (PA1(15))
3. RXD-------------MAX_USART2_TX (PA0(14))
4. TIMEPULSE-----MAX_Timepulse_INT2 (PA8(41))
5. EXTINT---------MAX_INT1 (PC8(39))
6. V_BCKP---------3.3V
7. VCC_IO---------3.3V
8. VCC-------------3.3V
9. RESET_N--------MAX_Reset (PC9(40))
10. GND-----------GND
11. RF_IN----------
12. GND-----------GND
13. Reserved------Reserved
14. VCC_RF--------
15. V_ANT---------5V
16. SDA------------I2C1_SDA (PB7(57))
17. SCL-------------I2C1_SCL (PB8(61))
18. SAFEBOOT_N-- Leave open for reconfiguration

### USB4135-GF-A:

### STLINK-V3SET:

1. BRIDGE_UART_RX---
2. BRIDGE_UART_CTS--
3. BRIDGE_UART_RTS--
4. T_JTMS/T_SWDIO---T_JTMS/T_SWDIO(PA13(46))
5. GNDDETECT---------
6. T_JTDO/T_SWDIO---T_JTDO/T_SWO(PB3(55))
7. BRIDGE_SPI_CLK-----
8. GND_2---------------
9. BRIDGE_CAN_RX----
10. BRIDGE_CAN_TX---
11. BRIDGE_UART_TX--
12. T_VCP_TX-----------T_VCP_TX(PA10(43))
13. T_JCLK/T_SWCLK---T_JCLK/T_SWCLK (PA14(49))
14. BRIDGE_SPI_NSS---
15. T_VCP_RX-----------T_VCP_RX (PA9(42))
16. BRIDGE_I2C_SCL----I2C1_SCL (PB8(61))
17. BRIDGE_I2C_SDA---I2C1_SDA (PB7(57))
18. BRIDGE_GPIO0-----
19. BRIDGE_GPIO1-----
20. BRIDGE_GPIO2-----
21. BRIDGE_GPIO3-----
22. 5V_OPT-------------5V
23. BRIDGE_SPI_MISO-
24. GND----------------
25. BRIDGE_SPI_MOSI-
26. GND2--------------
27. GND3--------------
28. T_JTDI--------------T_JTDI (PA15(50))
29. GND4--------------
30. T_VCC--------------3.3V
31. T_NRST-------------NRST(NRST(7))
32. T_SW_DIR-----------

### MT29F1G08ABAEAWP_E
1. NC_1------------------------NC
2. NC_2------------------------NC
3. NC_3------------------------NC
4. NC_4------------------------NC
5. NC_5------------------------NC
6. NC_6------------------------NC
7. Ready/Busy-----------------MT29 R/B (PC12(53))
8. Read Enable----------------MT29 RE (PC2(10))
9. Chip Enable----------------MT29 CS (PC4(24))
10. NC_7----------------------NC
11. NC_8----------------------NC
12. VCC_1---------------------3.3V
13. VSS_1---------------------GND
14. NC_9----------------------NC
15. NC_10---------------------NC
16. Command Latch Enable--MT29 CLE (PC5(25))
17. Address Latch Enable-----MT29 ALE (PC0(8))
18. Write Enable--------------MT29 WE (PC1(9))
19. Write Protect--------------MT29 WP (PC3(11))
20. NC_11---------------------NC
21. NC_12---------------------NC
22. NC_13---------------------NC
23. NC_14---------------------NC
24. NC_15---------------------NC
25. VSS1_1--------------------GND
26. NC_16---------------------NC
27. NC_17---------------------NC
28. NC_18---------------------NC
29. I/O0-----------------------MT29 I/O 0 PB0(26)
30.  I/O1----------------------MT29 I/O 1 (PB1(27))
31.  I/O2----------------------MT29 I/O 2 (PB2(28))
32.  I/O3----------------------MT29 I/O 3 (PC11(52))
33. NC_19--------------------NC
34. VCC1_1-------------------3.3V
35. NC_20--------------------NC
36. VSS_2---------------------GND
37. VCC_2---------------------3.3V
38. DNU_1--------------------DNU
39. VCC1_2-------------------3.3V
40. NC_21--------------------NC
41. I/O4----------------------MT29 I/O 4 (PC10(51))
42. I/O5----------------------MT29 I/O 5 (PB5(57))
43. I/O6----------------------MT29 I/O 6 (PB6(58))
44. I/O7----------------------MT29 I/O 7 (PD2(54))
45. NC_22--------------------NC
46. NC_23--------------------NC
47. DNU_2-------------------DNU
48. VSS1_2-------------------GND