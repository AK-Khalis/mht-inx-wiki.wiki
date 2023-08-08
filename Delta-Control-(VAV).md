Delta control functionality allows for controlling the VAV's. It is available as a module and can be enabled/disabled via the Instant Setup functionality.

# VAV Control

Allows for all 8 VAVs to be controlled via setting their levels as well as opening /closing them. A target is required to be selected, which is a single node (after selecting cluster). Then a list of 8 VAVs are available for selection. The VAVs user wishes to control can be selected via the checkbox against each. 

Now 3 commands can be sent to the selected VAVs. 
1. Open - A level of 100 is set
2. Close - A level of 0 is set
3. Set level - whatever is the user selected level in the level slider, is set to the selected VAVs

<img width="1348" alt="Screenshot 2023-08-08 at 10 14 37 PM" src="https://github.com/AK-Khalis/mht-inx-wiki/assets/66630992/48a687db-a64c-493f-9e73-3b88e6524d25">

## COAP Message
A coap message is sent to each selected VAV with the following characteristics
Command: set_vav <selected vav number 1-8> <selected range 0-100>
Resource: inx,network
Key: cmd
