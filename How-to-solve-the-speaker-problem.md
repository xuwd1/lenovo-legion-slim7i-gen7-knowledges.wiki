# How to solve the speaker problem

The problem that speaker cannot make any sound on Slim 7i IAH7 has been solved. We do some quick review on this problem first:

1. The laptop has two cs35l41 amplifiers from Cirrus Logics (this dual cs35l41 config is called CSC3551) that drive the speaker:
- Each cs35l41 is connected to PCH I2C_3 controller via I2C bus. On alderlake the I2C controllers are integrated into the PCH and is handled by the `intel_lpss_pci` driver. The two amplifiers have I2C address `0x40` and `0x41` respectively.
- Each cs35l41 has three pins: (at least I guess so)
    - The first is the reset pin. Both of the two cs35l41s have their reset pin connected to PCH GPIO.
    - The second is the interrupt pin. Both of the two cs35l41s have it connected to APIC.
    - The third is a GPIO whose function is usually assigned with `VSPK_SWITCH` in `cs35l41_hda` driver, and is sometimes also called `spkid`. I guess it is related to indexing/chip selecting.

2. For the two amps to work below has to be done:
- Each cs35l41 device has to be instantiated as i2c device first. (or some spi device. For example the SteamDeck has three cs35l41s that are connected via spi) This instantiation is handled by the `serial-multi-instantiate` driver in the kernel.
- 