This is my effort to port Linux kernel 3.10 to Tegra114 hardware. Tegra114 is the platform for the briefly lived Google ADT-1 developer device, codenamed Molly. 

***

The device has the following hardware features:

* 2GB DDR3L
* 4+1 Cortex-A15 processors
* 16GB Toshiba eMMC JEDEC 4.51 compliant
* Marvell SD8797 802.11n WLAN + Bluetooth (AVASTAR?) (SDIO)
* SMSC LAN7930 USB to Ethernet (100Mbps)
* Custom 72-core GPU
* TPS65913 PMIC (I2C)
* INA3221 High Current and Bus Voltage Monitor (I2C)
* NCT1008 Temperature Sensor (I2C)
* LP5521 LED Driver (I2C)

***

**Datasheets:**

LED Driver: [Download](http://www.ti.com/lit/ds/symlink/lp5521.pdf)

Voltage Monitor: [Download](http://www.ti.com/lit/ds/symlink/ina3221.pdf)

PMIC: [Download](https://datasheet.octopart.com/TPS65913B2B8YFFR-Texas-Instruments-datasheet-15032783.pdf)

Temp Sensor: [Download](https://www.onsemi.com/pub/Collateral/NCT1008-D.PDF)

SoC: Tegra 4 Technical Reference Manual available through Nvidia Developer Program (No NDA required)