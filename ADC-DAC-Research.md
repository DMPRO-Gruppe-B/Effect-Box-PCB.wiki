# Ting som står på Internett

## Klokking av ADC/DAC
[Fra denne posten](https://forums.xilinx.com/t5/Timing-Analysis/How-to-correctly-constrain-outputs-in-XDC/m-p/844612#M13795)
> That being said, you don't ever want the main clock of a DAC (or an ADC) to come from the FPGA. For these devices the quality of the clock (jitter) directly affects the quality of the analog signals. For this reason, almost all DACs have two clocks; one for clocking the analog section (i.e. DACCLK), and one for the digital data (DATACLK). These two clocks are allowed to be mesochronous; i.e. from the same clock source, but through two different paths with large and unknown phase differences between them. In fact, if you look at a (random) TI datasheet for a high speed parallel DAC (like this one) it actually shows you the clocking scheme; with a high performance clock driving DACCLK directly, and also clocking an FPGA which generates DATA and DATACLK.

> If this is not how you are clocking your DAC, then you will not be able to get reliable operation at these speeds...