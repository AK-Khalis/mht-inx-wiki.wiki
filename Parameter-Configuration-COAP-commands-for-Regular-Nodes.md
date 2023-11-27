All following COAP commands are in the following format

"resource" "context" "query" "cdata"

# Constant Current
"inx/actuators" "actuator[actuatornum]" "" "[sel]"

actuatornum - can be 1 or 2
sel -
* -1: CC Linear
* 0: CC PWM
* 255: disabled

# Constant Voltage
* resource - inx/actuators
* context - "actuator[actuatornum]" # actuatornum can be 1 or 2
* query - ""
* cdata - "[sel]"  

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
* resource - "inx/event"
* context - "attune"
* query - ""
* cdata - "[sel]" 

Possible values for sel are 
* 100 - enable
* 101 - disable

# Application - Maxwatt
* resource - inx/actuators
* context - "actuator[actuatornum]" # actuatornum can be 1 or 2
* query - ""
* cdata - "[maxwatt]"  

# Application - Emergency
resource - "inx/event"
* context - "attune"
* query - ""
* cdata - "[sel]" 

Possible values for sel are 
* 100 - enable
* 101 - disable

