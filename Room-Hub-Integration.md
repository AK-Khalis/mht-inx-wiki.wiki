Inspextor is integrated with the Cisco Room-Hub product. To enable and use Inspextor in conjunction with RoomHub, please follow the steps below:

# Enable RoomHub module

Under Management menu of inspextor, find and enable the RoomHub module.
![image](https://github.com/user-attachments/assets/78aa72a6-ec72-4b46-908d-4704437914a1)

This will install and start the cisco room-hub server product in the inspextor machine.

# Open Room Hub Admin
Room Hub Admin is automatically installed and started on port 8080 of the inspextor machine. You can access it by substituting port as follows.
If inspextor is accessed via http://localhost/inxs, then room hub admin can be accessed via **http://localhost:8080/**

![image](https://github.com/user-attachments/assets/02ee7f09-e2b2-45ee-8280-f5a42b27997f)

RoomHub is only available / accessible if the RoomHub module is enabled on Inspextor. 
Use 'admin' as Username and 'admin' as password to access roomhub server for configuration.

# Create an API User
In Inspextor, under Management, click on API User menu. Add a new API user and remember the ClientID and Client Secret. 

![image](https://github.com/user-attachments/assets/8c3f991f-da8e-4b86-bb19-396d8f1566e8)

# Configure RoomHub Admin to work with the Control Hub, Tablet device and Inspextor Lights and shades

This will require having access to Control Hub login.
please refer to the githib for more details 
https://github.com/cisco-ce/roomhub


## Download and Install Macro
In RoomHub Admin, Go to the Docs page on the Room Hub and download the RoomControl.js macro by clicking on 'Macro: Room Controller' Link.
This will download the controller js file into your downloads folder. Locate it as it will be needed in the next step in Control Hub.

![MacroDownload](https://github.com/user-attachments/assets/6d290e0d-3b46-4796-a998-06ed19f6df84)

## Install macro on the Control hub
* In the local web interface of the Control Hub, Log in, launch the macro Editor.
* Click import from file and upload the downloaded file from previous step.

![MacroUpload](https://github.com/user-attachments/assets/39febb0d-886b-4966-8c19-f50bc511000d)

* In the uploaded macro file, change the domain to URL of Room Hub Admin, for ex http://localhost:8080/
* Change the password to 'macro'. Please see example image below:

![MacroEditor](https://github.com/user-attachments/assets/48a87c75-e387-41ad-92c2-60984b0ef828)

Don't enable the macro yet.

## Configure the Device in Room Hub Admin
* Note the serial number of the video device (similar to FDO224416LQ) from Control Hub.
* Open the config page on the Room Hub admin page.
* Modify the config and change the URL for the Inx1 gateway as shown below:
<Add Image Here>
* Add a room.
* Enter the device serial number and the appropriate smart building resources. Save the configuration.

## Enable the Macro on Control Hub
* Enable the macro on the device. This is done by toggling the button against the macro. It will now install the appropriate UI extensions (Lights, Shades, Report Issue).
* Verify that the UI extensions appear, and use them to control lights and shades in the room

## Testing and Troubleshooting
* If you don't have physical access to the room, use the preview tool in the UI extensions editor (requires local access) and tap the buttons to ensure the smart integrations respond as expected.
* If nothing happens when you press the UI buttons, check the Log view on the Room Hub admin page. It will show any errors in incoming and outgoing HTTP requests, as well as descriptions. Ensure everything is configured correctly.

