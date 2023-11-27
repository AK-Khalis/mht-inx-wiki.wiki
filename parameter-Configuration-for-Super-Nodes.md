All following COAP commands are in the following format. All words in [] are placeholders.
```
"resource" "context" "query" "cdata"
```
COAP command has can be sent to all 8 channels for Super nodes

# Global Placeholder Values
* channel - can be 1 to 8

# Constant Current
```
"inx/actuators/actuator[channel]" "cccv" "" "[sel]"
```

# Constant Voltage
```
"inx/actuators" "actuator[channel]" "cccv" "" "[sel]"
```

