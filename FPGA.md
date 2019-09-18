The FPGA is a very complicated component, which requires a lot of extra components to function. This page is mostly a summary of the information in the PCB user guide for the FPGA, and the PCB lecture slides.

We are using the Artix-7 FTG256-XC7A100T model. It is more powerful, but also requires more supporting circuitry.

[FPGA PCB User guide](https://www.xilinx.com/support/documentation/user_guides/ug483_7Series_PCB.pdf)

[PCB lecture slides](https://ntnu.blackboard.com/bbcswebdav/pid-773577-dt-content-rid-22206504_1/courses/194_TDT4295_1_2019_H_1/pcbdesign.pdf) (the last slide shows the whole FPGA)

# Power
The FPGA requires 1.0V, 1.8V and 3.3V, and those has to be turned on in the right order (TODO: which order)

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

(TODO: How many banks do we use?)

The limitations on the capacitors are listed on page 19 of the user guide.