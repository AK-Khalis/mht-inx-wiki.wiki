Emergency Mode `em_mode` is a feature that forces the node to 100% dim when communication with `inx` is lost. When this mode is enabled `inx` should send a stay alive message.

The emergency mode becomes active when a timeout counter `em_time` decrements to zero. The counter changes once per second. The responsibility of `inx` is to refresh this counter before it expires. This will allow the node to stay alive in normal operation. Once the timeout expires the node is in active emergency and does not allow dim changes. It will remain active until `em_mode` is disabled or `em_time` is greater than zero.

# Console Usage
```
set_em_mode true   # enable emergency mode
set_em_mode false  # disable emergency mode
get_em_mode        # print emergency mode enable
set_em_time 10     # set the present time and also save to EEPROM
get_em_time        # print present time in seconds
reload_em_time     # reload initial em_time saved in EEPROM
```
# CoAP Usage
```
PUT network em_mode "true"  # enable emergency mode
PUT network em_mode "false" # disable emergency mode
GET network em_mode         # get emergency mode enable
PUT network em_time 10      # integer <0-255> seconds
GET network em_time         # get present time in seconds
```
# Stay Alive Event

The timeout can be refreshed directly by writing a new value to `em_time`. Or it can be refreshed after receiving a `stay_alive` event. The event method is preferred so that the `em_time` does not have to be repeatedly written to EEPROM. Instead the counter is just reset to the `em_time` initial value saved in EEPROM. Additionally, events can match on cluster so `stay_alive` can be broadcasted but execute on just a particular cluster.

```
PUT event "stay_alive" "em_cluster"
```

## How to Configure Emergency Mode Waiting Time and Emergency Stay Alive Percentage Value?

Emergency Stay Alive Percentage is used to determine the frequency at which the system sends stay alive commands to nodes.

**Stay Alive Send Frequency Calculation:**

```
**Stay Alive Send Frequency** = (**Emergency Mode Waiting Time** X **Emergency Stay Alive Percentage**) / **100**
```


Super Admins can configure the default Emergency Mode Waiting Time and Emergency Stay Alive Percentage values globally.

### Steps to Configure

1. Navigate to the **Inspextor Settings** page by selecting **Configuration → Inspextor Settings** from the side menu.

![Image](https://github.com/AK-Khalis/mht-inx-wiki/blob/main/emmode/em03.png)

2. **Set Default Emergency Time Value**:
   - Enter the desired value in the **Default Emergency Time** field.
   - Click the **Save** button to apply the changes.

3. **Set Emergency Stay Alive Percentage Value**:
   - Enter the desired percentage in the **Emergency Stay Alive Percentage** field.
   - Click the **Save** button to apply the changes.

By configuring these settings, Super Admins can ensure that stay alive commands are sent at appropriate intervals to maintain node functionality during emergency mode.


# Conclusion

Emergency mode (`em_mode`) is an essential feature for ensuring that nodes maintain 100% dimming in the event of communication loss with `inx`. By utilizing the console and CoAP commands, administrators can manage the emergency mode and its associated timeout counter (`em_time`). The stay alive event mechanism allows for efficient refreshing of the timeout without repeatedly writing to EEPROM. 

