Pull schedule allows users to pre-organized nodes into clusters and rename the various actuators/channels and occupancy sensors according to their liking. It is like a definition that you make and can be reused to auto organize the nodes at initial setup and anytime you do resets of the environment. The functionality can be accessed via the menu “Pull Schedules” under Commissioning.

<img width="289" alt="image" src="https://github.com/AK-Khalis/mht-inx-wiki/assets/66630992/573ad0d3-edfa-45a9-8c04-f27122cb1ef4">

The heart of the pull schedule system is an excel file (the definition). There is a sample template provided which can be downloaded and filled with data appropriately and can be used for uploading to the system. This can be done by clicking on the “Download Template” link.

<img width="452" alt="image" src="https://github.com/AK-Khalis/mht-inx-wiki/assets/66630992/b02e0194-dee6-40cb-bbc1-a666c10c12c4">

# Fields in the pull schedule file

The excel file that gets downloaded has the following fields.

<img width="452" alt="image" src="https://github.com/AK-Khalis/mht-inx-wiki/assets/66630992/9a3174da-153f-466e-a37c-b965afb31765">

## Node Serial
Serial# of the node. The unique identifier of the node that you want to organize.

## Type
There are 2 possible values for this. ‘Regular’ and ‘Super’. They signify if the node is a regular node or a super node.

## NodeName
This can be used to rename the node if needed (optional)

## Ch1-8 Name 
Ch1-8 Cluster
Channel Name/Cluster field combination is available for each channel. There can be upto 8 channels for Super node and 2 channels for Regular node. So in the name field can be used to rename the channel/driver and cluster field can be used to specify the cluster of the node. 

## Input1-8 Name
Input 1-8 Cluster
Input/Occupancy Sensor Name/Cluster combination can be used to rename or change the cluster of the occupancy sensor of a node. For a Regular node, there is one occupancy sensor and for a Super node, there are 8 occupancy sensors.

## MHT-WS Name
MHT-WS Cluster
These fields can be used to rename and change the cluster of the Wall switch associated with the node.




