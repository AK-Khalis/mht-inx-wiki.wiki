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

Once the excel file is compiled, one can upload the file into the system using the “Import schedule” button.

Importing will load the records and display them in a popup where any errors in the file are highlighted and allows the user to edit the values of all the cells. Once you have made sure all edits are made (if required), then user must select the Import Action. Import has 2 options, “Replace current mapping” or “Add to current mapping”. First option allows to replace all existing mapping with the new mapping from the excel being uploaded. Second allows to append from excel to existing mapping.

<img width="452" alt="image" src="https://github.com/AK-Khalis/mht-inx-wiki/assets/66630992/7696eeb4-4af9-47b2-9fca-f8f5882f8c30">

Once uploaded the pull schedule shows up in a table 

<img width="452" alt="image" src="https://github.com/AK-Khalis/mht-inx-wiki/assets/66630992/388a5053-d00b-4f87-a680-ae89b04dff54">

The pull schedule records can be viewed and edited. To view the records under a pull schedule, click on the eye icon.

<img width="22" alt="image" src="https://github.com/AK-Khalis/mht-inx-wiki/assets/66630992/e36abb9c-a273-446f-ba78-4a5dab610c56">

The records are fetched and displayed.

<img width="452" alt="image" src="https://github.com/AK-Khalis/mht-inx-wiki/assets/66630992/8a880931-dc68-42c9-a071-30eca6fd3e61">

The download icon allows for the pull schedule to be downloaded again into excel format.
<img width="23" alt="image" src="https://github.com/AK-Khalis/mht-inx-wiki/assets/66630992/bda28f3c-82e2-43e4-9fe7-769ddaabe4bc">

The delete/trash icon allows for the pull schedule to be deleted from system.
<img width="21" alt="image" src="https://github.com/AK-Khalis/mht-inx-wiki/assets/66630992/8c9ac4d5-c4f2-4006-bb4a-2593edb1e51d">

The records fetched via the eye icon can be edited by clicking on the edit option against each record.
<img width="29" alt="image" src="https://github.com/AK-Khalis/mht-inx-wiki/assets/66630992/46092be0-e008-420a-9475-083740bf0ead">
<img width="452" alt="image" src="https://github.com/AK-Khalis/mht-inx-wiki/assets/66630992/5bb27807-db71-49de-a163-e59aeaeb87be">

Cluster Mapping toggle (Enable/Disable)
<img width="256" alt="image" src="https://github.com/AK-Khalis/mht-inx-wiki/assets/66630992/426e349e-3f46-47fa-a172-9706d3c4072c">

For the pull schedule to be applied to the system, the Cluster Mapping toggle has to be enabled. Once enabled, please wait for 10-15 minutes for the nodes to be placed in their appropriate clusters. If you want to speed up the process, repopulate option can be used. That will organise the nodes in a few minutes instead.

# Actual Nodes / Pull schedule
The functionality also displays how many actual nodes exist in the system vs the count of nodes specified in the pull schedule.

<img width="452" alt="image" src="https://github.com/AK-Khalis/mht-inx-wiki/assets/66630992/94749c04-0a84-4bcb-84b8-785a1eccd2d4">

