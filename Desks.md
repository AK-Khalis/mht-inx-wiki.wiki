## Introduction

Desks is a comprehensive system designed for creating and managing floor maps and desks within those floors. Users can access detailed information about desk status, including occupancy, temperature, and humidity. Admin users have the additional capabilities of creating, modifying, and deleting floors and desks, while other users are limited to viewing floor listings and desk statuses.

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

![Image](https://github.com/AK-Khalis/mht-inx-wiki/blob/main/desk/floor2.png)

2. A confirmation window will appear.
3. Confirm the deletion to remove the floor and all associated desks.

## 1.4 Viewing Desks in a Floor

- Click on the "View" button on the floor listing to display all desks on that particular floor.

---

# 2. Desk Management and Status View

Users can view desks on the selected floor.
Admin users can create, modify, delete, and view desk status details.
Regular users can only view desks and their status.

## 2.1 How to add a Desk to the Floor

1. Admin users can click on the desired location to add a desk.
2. A popover will appear.
3. Click on the "Add Desk" button in the popover.
4. In the modal window, provide desk details such as name, unique serial number (from sensor), and desk type.
5. Click "Save" to add the new desk and display a marker representing the desk on the floor.

## 2.2 How to modify Desk Info

1. Admin users can click on the desired desk marker on the floor.
2. Click on the "Edit" button in the popover.
3. A modal window will appear.
4. Make the necessary changes.
5. Click "Save" to update the desk information.

## 2.3 How to move desk to another Location?

1. Admin users can drag and drop desk markers to change their location.
2. A modal window will confirm the desk's location change.
3. Click "Yes" to confirm the changes.

## 2.4 How to delete Desk Info?

1. Click on the "Edit" button on the desk marker's popover.
2. A modal window will appear.
3. Click on the "Delete" button in the modal window.
4. Confirm the deletion to remove the mapped desk from the floor.

## 2.5 How to View Desks Status?

- Click on the "View" button on the desk's popover to show the desks' status in a modal window.
- Users without admin roles can view desk status by clicking on the desk's marker.

## 2.6 Desk Marker Colors and Occupancy Status

- Grey: Desk is inactive or not responding.
- Green: Desk is active and vacant.
- Orange: Desk is active and occupied.
- Red: Desk is active, but there is a sensor error.

## 2.7 Summary View of Floor

- An additional feature, the "Summary View," is available to display the entire floor status.
- Occupancy is represented as "Occupied Desk Count / Total Desk Count."
- Other metrics show the latest average values of desks on the floor, providing a comprehensive overview of the floor's status.

