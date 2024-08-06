Inspextor is integrated with the Cisco Room-Hub product. To enable and use Inspextor in conjunction with RoomHub, please follow the steps below:

# Enable RoomHub module

Under Management menu of inspextor, find and enable the RoomHub module.
![image](https://github.com/user-attachments/assets/78aa72a6-ec72-4b46-908d-4704437914a1)

This will install and start the cisco room-hub server product in the inspextor machine.

# Open Roomhub Server
RoomHub Server is automatically installed and started on port 8080 of the inspextor machine. You can access it by substituting port as follows.
If inspextor is accessed via http://<ip or hostname>/inxs, then roomhub server can be accessed via **http://<ip or hostname>:8080/**

![image](https://github.com/user-attachments/assets/02ee7f09-e2b2-45ee-8280-f5a42b27997f)

RoomHub is only available / accessible if the RoomHub module is enabled on Inspextor. 
Use 'admin' as Username and 'admin' as password to access roomhub server for configuration.

# Create an API User
In Inspextor, under Management, click on API User menu. Add a new API user and remember the ClientID and Client Secret. 

![image](https://github.com/user-attachments/assets/8c3f991f-da8e-4b86-bb19-396d8f1566e8)

# Configure RoomHub Server to work with the Cisco Control Hub, Tablet device and Inspextor Lights and shades

This will require having access to RoomHub Control Hub and login access to that device from Cisco.

## Download and Install Macro
In RoomHub Server, Go to the Docs page on the Room Hub and download the RoomControl.js macro.

## Install macro on the RoomHub Control hub
Locate the device and tap 'Install Macro'
In the local web interface of the Control Hub, Log in, launch the macro Editor and upload the macro.

## Configure the Device
