## CloudBrick 2out-pwm model
This model use 2 PWM output to support 2 analog output (for example, to connect to 2 motors).

### Set the power of OUTPUT 1
You have to send an mqtt message like : \
`{ "O1_pwr" : <value> }` \
where `<value>` is an integer between -1024 and 1024. \
If `<value>` is zero, the output is switched off. \
If `<value>` is less then zero, the device automatically invert the polarity of the output (and the direction of the motor, for example).

### Set the power of OUTPUT 2
You have to send an mqtt message like : \
`{ "O2_pwr" : <value> }` \
where `<value>` is an integer between -1024 and 1024. \
If `<value>` is zero, the output is switched off. \
If `<value>` is less then zero, the device automatically invert the polarity of the output (and the direction of the motor, for example).





### Set the polarity/direction of OUTPUT 1
You have to send an mqtt message like : \
`{ "O1_dir" : <value> }` \
where `<value>` is 0 or 1
**Note** : if you followed the best practices for motors, 0 is the forward direction, 1 the backward direction.

### Set the polarity/direction of OUTPUT 2
You have to send an mqtt message like : \
`{ "O2_dir" : <value> }` \
where `<value>` is 0 or 1
**Note** : if you followed the best practices for motors, 0 is the forward direction, 1 the backward direction.


