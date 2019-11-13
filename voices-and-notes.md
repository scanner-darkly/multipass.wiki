Typically a multipass app will produce some notes. How these notes will be output exactly depends on the hardware used. With multipass there are currently two ways to do it:

- Set CV and gate output values directly or send I2C commands to a specific device
- Use voice allocation and note functions provided by multipass

#### Setting CV and gate outputs directly

To set CV and gate outputs directly use [the outputs functions](https://github.com/scanner-darkly/multipass/blob/master/interface.h#L91). The main two functions are:

`void set_cv(uint8_t output, int16_t value)`  
`void set_gate(uint8_t output, uint8_t on)`

As different devices or modules will have a different number of available outputs you might want to use `get_cv_input_count` and `get_gate_input_count` functions to determine the actual number. The set functions are self guarded however, so it's safe to use `set_cv` and `set_gate` even on a non existing output.

Typically you don't even need to check how many outputs are available. Let's say your app produces 4 CVs. You can simply update them using output numbers 0..3 (output numbers are 0-based), and when running on ansible or teletype you will get all 4 CVs, but the same firmware will only use the 2 available CV outputs on white whale without any modification needed. You really only need to check the number of outputs if the app behaviour needs to change based on how many outputs are available.

For voltage value range -16383..16383 range is mapped to -10V.._10V range. Please note monome eurorack modules only use 0..10V range. For convenience, `MAX_LEVEL` constant is provided. 

#### Sending I2C commands directly

Multipass currently supports [Telexi, Telexo, ER-301 and Just Friends I2C commands](https://github.com/scanner-darkly/multipass/blob/master/interface.h#L153). Each device has its own specific set of commands, so you can do things like choose a waveform on Telexo, for instance, but all of them with the exception of Telexi have functions for updating CVs and gates. 

In order to use these functions you will need to set multipass to act as an I2C leader:

`set_as_i2c_leader();`

You can switch it between a leader and a follower at any point. For more information refer to [[using I2C]].

#### Voice allocation and note functions





