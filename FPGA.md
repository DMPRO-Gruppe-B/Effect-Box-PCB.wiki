The FPGA is a very complicated component, which requires a lot of extra components to function. This page is mostly a summary of the information in the PCB user guide for the FPGA, and the PCB lecture slides.

We are using the Artix-7 FTG256-XC7A100T model. It is more powerful, but also requires more supporting circuitry.

### References:
* [Artix-7 datasheet](https://www.xilinx.com/support/documentation/data_sheets/ds181_Artix_7_Data_Sheet.pdf)

* [FPGA PCB User guide](https://www.xilinx.com/support/documentation/user_guides/ug483_7Series_PCB.pdf)

* [Packaging information](https://www.xilinx.com/support/documentation/user_guides/ug475_7Series_Pkg_Pinout.pdf) (including [pin definitions](https://www.xilinx.com/support/documentation/user_guides/ug475_7Series_Pkg_Pinout.pdf#G3.285780))

* [PCB lecture slides](https://ntnu.blackboard.com/bbcswebdav/pid-773577-dt-content-rid-22206504_1/courses/194_TDT4295_1_2019_H_1/pcbdesign.pdf) (the last slide shows the whole FPGA)

### Table of contents:
* [Power](#power)
    * [Decoupling capacitors](#decoupling-capacitors)
* [I/O](#io)
    * [Banks](#banks)
    * [Reference voltage](#reference-voltage)
* [Configuration](#configuration)
* [XADC](#xadc)

# Power
The FPGA requires 1.0V, 1.8V and 3.3V, and those has to be turned on in the right order (TODO: which order)

The FPGA has several different power inputs.
* Vccint: Internal supply voltage, -0.5V - 1.1V
* Vccaux: Auxiliary supply voltage, -0.5V - 2.0V
* Vccbram: Block RAM supply voltage, -0.5V - 1.1V
* Vcco: Output driver for I/0 banks, -0.5V - 3.6V
* Vref: Input reference voltage, -0.5V - 2.0V

## Decoupling capacitors
Each power input (Vccint, Vccbram, Vccaux and Vcco) require different sets of decoupling capacitors. The exact requirement, as given in [Table 2-2 on page 15 of the user guide](https://www.xilinx.com/support/documentation/user_guides/ug483_7Series_PCB.pdf#G5.444827), is:
* Vccint
    * 1x330 μF
    * 6x4.7 μF
    * 8x0.47 μF
* Vccbram
    * 1x100 μF
    * 2x0.47 μF
* Vccaux
    * 1x47 μF
    * 2x4.7 μF
    * 3x0.47 μF
* Vcco bank 0
    * 1x47 μF
* Vcco other banks, per bank
    * 1x47 μF
    * 2x4.7 μF
    * 4x0.47 μF

Note: The Vcco banks (not bank 0) can take either 47 μF or 100 μF. It's not clear how they differ.

The limitations on the capacitors are listed on page 19 of the user guide.

# I/O
The FPGA has banks with 50 I/O pins each (except bank 0, the configuration bank). These banks are powered individually, so we only activate the ones we need. It's recommended in the datasheet that we connect the pins we don't use either to Vcc, GND or a floating plane. The pins we use need pull-up/down resistors, depending on how they are used (TODO: Can this be handled in the chip at either end? How big should the resistor be?).

The FPGA has HP (high performance) and HR (high range) I/O banks. The HP banks are designed for high speed communication, and can only take up to 1.8V. The HR banks are slower, but can go up to 3.3V. We should probably only use HR banks.

Banks 14 and 15, which are the only full banks we have available, are HR.

## Types of I/O pins
Most I/O pins can have multiple available functions, which is reflected in the pin name. For example, name ´IO_L13P_T2_MRCC_14` means:
* `IO`: It can be used as a I/O pin
* `L`: It's a part of a pair
* `13`: It's pin number 13 in this bank
* `P`: It's the `P` part of the pair (the other option is `N`)
* `T2`: It belongs to the memory byte group 2
* `MRCC`: It can be used as a clock
* `14`: It's part of bank 14

For a full explanation of the naming scheme and available functions, see the [pin definition](https://www.xilinx.com/support/documentation/user_guides/ug475_7Series_Pkg_Pinout.pdf#G3.285780)

## Reference voltage
The FPGA requires a reference voltage (Vref) to determine whether a input signal is high or low. This can be provided to each bank separately, or we can tell the FPGA to use an internal reference. When using the internal reference the Vref pins can be used as normal I/O pins.

(TODO: Does this matter for our use?)

# Configuration
[Reference](https://www.xilinx.com/support/documentation/data_sheets/ds180_7Series_Overview.pdf#G1325485)

The FPGA can hold a configuration of up to 450 Mb (it's unclear how much our FPGA has, but it's not more than this). The on-board storage is volatile, so it has to be flashed again on every boot. The FPGA can connected directly to a SPI (x1, x2 or x4) Flash, and load the configuration from that. The bus width is detected automatically.

# XADC
The FPGA has an internal ADC. This is probably not convenient to use, or not optimized for music. The XADC uses the VCCADC, GNDADC, VP_0 and VN_0. However, it's unclear whether these should be floating, tied to ground, or something else if the XADC is not used.