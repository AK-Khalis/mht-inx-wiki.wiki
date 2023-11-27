All following COAP commands are in the following format. All words in [] are placeholders.
```
"resource" "context" "query" "cdata"
```
COAP command has to be sent to both channels for Regular nodes if command is sent to actuator

# Global Placeholder Values
* channel - can be 1 or 2 for Regular nodes

# Constant Current
```
"inx/actuators" "actuator[channel]" "" "[sel]"
```

Possible values for sel are
* -1: CC Linear
* 0: CC PWM
* 255: disabled

# Constant Voltage
```
"inx/actuators" "actuator[channel]" "" "[sel]"
```

Possible values for sel are
* 1: 12V CV
* 2: 24V CV
* 3: 36V CV
* 4: 48V CV
* 5: TEKNION DESK 36V CV both channels, 15W 10% channel 1, 70W 10% channel 2
* 6: TEKNION USBC 36V CV both channels, 1W 0% channel 1, 72W 100% channel 2
* 7: CC Extender RGBW
* 8: Test CC both channels 10W 100%
* 9: TEKNION DUAL CV 36V 15W 10% channel 1, 24V 72W 100% channel 2
* 10: Battery Backup Device CC 72W 100%
* 11: Delta Controls VAV 24V CV
* 12: Door Lock 24V CV
* 13: not assigned
* 14: CV Extender RGBW
* 255: disabled

# Application - Regular

# Application - AT
```
"inx/event" "attune" "" "[sel]" 
```

Possible values for sel are 
* 100 - enable
* 101 - disable

# Application - Maxwatt
```
"inx/actuators" "actuator[channel]" "" "[maxwatt]"
```

# Application - Node Extender
```
"inx/network" "cmd" "" "set_cccv 3 5"
```

# Application - Desk
```
"inx/actuators" "actuator[channel]" "" "[maxwatt]"
```

# Application - VAV
```
"inx/network" "cmd" "" "set_vav [channel] 50"
```

# Application - Emergency
Send to both channels
```
"inx/actuators" "actuator[channel]" "cccv" "10"
"inx/actuators" "actuator[channel] "maxw" "554"
"inx/network" "cmd" "" "set_dim [channel] 50"
```
# Feature - Fade
Send to selected channels
```
"inx/actuators" "actuator[channel]" "fadetime" "[fadetime]"
```
# Feature - Channel Detection

```
```
# Input - Motion Policy

```
"inx/actuators" "actuator[channel]" "motdsbl" "[sel]"
Send to both channels
```
Possible values for sel are 
* 3 - Disable motion
* 33 - Enable motion

