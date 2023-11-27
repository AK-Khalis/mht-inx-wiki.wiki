All following COAP commands are in the following format. All words in [] are placeholders.
```
"resource" "context" "query" "cdata"
```
COAP command has to be sent to both channels for Regular nodes if command is sent to actuator

# Global Placeholder Values
* channel - can be 1 or 2 for Regular nodes and between 1-8 for Super Nodes

# Constant Current
```
"inx/network" "cmd" "" "set_cccv [channel] [sel]"
```

Possible values for sel are
* -1: CC Linear
* 0: CC PWM
* 255: disabled

# Constant Voltage
```
"inx/network" "cmd" "" "set_cccv [channel] [sel]"
```

Possible values for sel are
* 1: 12V CV
* 2: 24V CV
* 3: 36V CV
* 4: 48V CV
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
"inx/network" "cmd" "" "set_max_watt [maxwatt]"
```

# Application - Desk
```
"inx/network" "cmd" "" "set_cccv [sel] 5"
```
Possible values for sel
* 1 - Table
* 2 - USBC
* 3 - Both

# Application - Node Extender
```

```

# Application - VAV
```
"inx/network" "cmd" "" "set_vav [channel] 50"
```

# Application - Emergency
Send to both channels
```
"inx/actuators/actuator[channel]" "cccv" "" "10"
"inx/actuators/actuator[channel] "maxw" "" "554"
"inx/network" "cmd" "" "set_dim [channel] 50"
```
# Feature - Fade
Send to selected channels
```
"inx/actuators/actuator[channel]" "fadetime" "" "[fadetime]"
```
# Feature - Channel Detection

```
```
# Input - Motion Policy

```
"inx/actuators" "motdsbl" "" "[sel]"
```
Possible values for sel are 
* 3 - Disable motion
* 33 - Enable motion

# Color control 

```
"inx/network" "cmd" "" "clear_color_group [channel] [sel]"
```
Possible values for sel are 
* AT
* RGBW

# Input Selection

```
"inx/sensors/input[channel]" "sentype" "" "[sel]"
```
Possible values for sel are 
* INPUT_LH
* INPUT_HL
* INPUT_LH_OR_HL
