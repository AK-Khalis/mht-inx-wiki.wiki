## Introduction
Welcome to the cutting-edge world of Power over Ethernet (PoE) desks, a transformative solution presented by MHT Technologies. In this documentation, we explore the innovative integration of PoE technology into modern workspace design, offering a seamless, clutter-free, and efficient work environment.

What is PoE?
Power over Ethernet is a technology that enables electrical power to be passed along with data over standard Ethernet cabling. This allows a single cable to provide both data connection and electric power to devices such as wireless access points, IP cameras, and, in our case, sophisticated office desks.

Advantages of PoE Desks
Simplicity and Cost Savings: With PoE, electrical power requirements are streamlined, reducing the need for additional power supplies and outlets.
Flexibility: PoE desks can be placed or moved to where they are needed without concern for the availability of power outlets.
Safety: PoE delivers a low-voltage power supply, minimizing the risk of electric shock and fire hazard.
Reliability: PoE power comes from a central and universally compatible source, which can be backed-up by an uninterruptible power supply, ensuring consistent operability.
Scalability: It's easy to add or adjust the configuration as your office needs change.

---

# 1. Floor Management

Users can view a list of floors.
Admin users have the ability to create, modify, delete, and view floor details.
Regular users can only view floor details.

![Image](https://github.com/AK-Khalis/mht-inx-wiki/blob/main/desk/floor1.png)

## 1.1 How to add a Floor Map?

1. Click on the "+ New Floor" button.

![Image](https://github.com/AK-Khalis/mht-inx-wiki/blob/main/desk/floor2.png)

2. A modal window will appear.

![Image](https://github.com/AK-Khalis/mht-inx-wiki/blob/main/desk/floor3.png)

3. Provide floor details, including floor name, including clusters, and upload a floor image.

![Image](https://github.com/AK-Khalis/mht-inx-wiki/blob/main/desk/floor4.png)

4. Click the "Save" button to add the new floor details to the listing.

![Image](https://github.com/AK-Khalis/mht-inx-wiki/blob/main/desk/floor5.png)

## 1.2 How to modify Floor Info?

1. Click on the "Edit" button on the floor listing.

![Image](https://github.com/AK-Khalis/mht-inx-wiki/blob/main/desk/floor6_0.png)

2. A modal window will appear.
3. Make the necessary changes.

![Image](https://github.com/AK-Khalis/mht-inx-wiki/blob/main/desk/floor6_1.png)

4. Click "Save" to update the floor information.

## 1.3 How to remove Floor Information?

1. Click on the "Delete" button on the floor listing.

![Image](https://github.com/AK-Khalis/mht-inx-wiki/blob/main/desk/floor7_0.png)

2. A confirmation window will appear.

![Image](https://github.com/AK-Khalis/mht-inx-wiki/blob/main/desk/floor7_1.png)

3. Confirm the deletion to remove the floor and all associated desks.

## 1.4 Viewing Desks in a Floor

![Image](https://github.com/AK-Khalis/mht-inx-wiki/blob/main/desk/floor8_0.png)

- Click on the "View" button on the floor listing to display all desks on that particular floor.

---

# 2. Desk Management and Status View

Users can view desks on the selected floor.
Admin users can create, modify, delete, and view desk status details.
Regular users can only view desks and their status.

![Image](https://github.com/AK-Khalis/mht-inx-wiki/blob/main/desk/nd01.png)

## 2.1 How to Add a Desk to the Floor

1. Admin users can click on the desired location to add a desk.
2. A popover will appear.

![Image](https://github.com/AK-Khalis/mht-inx-wiki/blob/main/desk/desk1.png)

3. Click on the "Add Desk" button in the popover.

![Image](https://github.com/AK-Khalis/mht-inx-wiki/blob/main/desk/desk1_1.png)

4. In the modal window, provide desk details such as name, unique serial number (from sensor), and desk type.

![Image](https://github.com/AK-Khalis/mht-inx-wiki/blob/main/desk/desk1_2.png)

5. Click "Save" to add the new desk and display a marker representing the desk on the floor.

![Image](https://github.com/AK-Khalis/mht-inx-wiki/blob/main/desk/nd02.png)

## 2.2 How to modify Desk Info

1. Admin users can click on the desired desk marker on the floor.
2. Click on the "Edit" button in the popover.

![Image](https://github.com/AK-Khalis/mht-inx-wiki/blob/main/desk/nd04.png)

3. A modal window will appear.
4. Make the necessary changes.

![Image](https://github.com/AK-Khalis/mht-inx-wiki/blob/main/desk/desk2_3.png)

5. Click "Save" to update the desk information.

## 2.3 How to move desk to another Location?

1. Admin users can drag and drop desk markers to change their location.
2. A modal window will confirm the desk's location change.

![Image](https://github.com/AK-Khalis/mht-inx-wiki/blob/main/desk/desk_move.png)

3. Click "Yes" to confirm the changes.

## 2.4 How to delete Desk Info?

1. Click on the "Edit" button on the desk marker's popover.

![Image](https://github.com/AK-Khalis/mht-inx-wiki/blob/main/desk/nd04.png)

2. A modal window will appear.

![Image](https://github.com/AK-Khalis/mht-inx-wiki/blob/main/desk/desk3_1.png)

3. Click on the "Delete" button in the modal window.

![Image](https://github.com/AK-Khalis/mht-inx-wiki/blob/main/desk/desk3_2.png)

4. Confirm the deletion to remove the mapped desk from the floor.

## 2.5 How to View Desks Status?

![Image](https://github.com/AK-Khalis/mht-inx-wiki/blob/main/desk/desk4.png)

- Click on the desk marker it will show desk status on left side.

![Image](https://github.com/AK-Khalis/mht-inx-wiki/blob/main/desk/nd05.png)

- Users without admin roles can view desk status by clicking on the desk's marker.

![Image](https://github.com/AK-Khalis/mht-inx-wiki/blob/main/desk/nd06.png)

# 3. Unassigned Desk Management

The system detects all available desk nodes on the instance, allowing admin users to manage them.

## Where to Find Unassigned Desk Nodes and How to Add to Floor?

1. View the unassigned desks list on the floor management page.

![Image](https://github.com/AK-Khalis/mht-inx-wiki/blob/main/desk/deskun1.png)

2. Admin can add a desk to the desired floor or copy the serial number and add the desk following the steps in "[How to Add a Desk to the Floor](#21-how-to-add-a-desk-to-the-floor)" section.

![Image](https://github.com/AK-Khalis/mht-inx-wiki/blob/main/desk/deskun2.png)

3. Click the "+" icon on the unassigned node.

![Image](https://github.com/AK-Khalis/mht-inx-wiki/blob/main/desk/deskun3.png)

4. If there's only one floor, the desk will be automatically selected for that floor.

![Image](https://github.com/AK-Khalis/mht-inx-wiki/blob/main/desk/deskun4.png)

5. If multiple floors exist, a modal will appear to select the floor. Click "Add to Floor" after selecting the floor.

![Image](https://github.com/AK-Khalis/mht-inx-wiki/blob/main/desk/deskun5.png)

6. Admin user can click the location of the desk on the floor map with an info

![Image](https://github.com/AK-Khalis/mht-inx-wiki/blob/main/desk/deskun6.png)

7. Fill other details, and click the "Save" button

![Image](https://github.com/AK-Khalis/mht-inx-wiki/blob/main/desk/deskun7.png)

8. View the added desk on the specific floor.

![Image](https://github.com/AK-Khalis/mht-inx-wiki/blob/main/desk/deskun8.png)

# 4. Desk Marker Colors and Occupancy Status

![Image](https://github.com/AK-Khalis/mht-inx-wiki/blob/main/desk/desk5.png)

- Grey: Desk is inactive or not responding.
- Green: Desk is active and vacant.
- Orange: Desk is active and occupied.
- Red: Desk is active, but there is a sensor error.

# 5. Summary View of Floor

![Image](https://github.com/AK-Khalis/mht-inx-wiki/blob/main/desk/nd07.png)

- An additional feature, the "Summary View," is available to display the entire floor status.

![Image](https://github.com/AK-Khalis/mht-inx-wiki/blob/main/desk/nd08.png)

- Occupancy is represented as "Occupied Desk Count / Total Desk Count."
- Other metrics show the latest average values of desks on the floor, providing a comprehensive overview of the floor's status.

