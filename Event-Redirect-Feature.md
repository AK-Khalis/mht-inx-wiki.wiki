# Introduction

InspeXtor introduces a powerful new feature called **Event Redirect**, which enables users to configure automated actions that apply changes to clusters when specific events occur on an instance. This feature is particularly useful for users looking to streamline their processes by automatically responding to various events within the system. By defining Event Redirection rules, InspeXtor ensures that when an event occurs at the source (node or cluster), corresponding actions are automatically applied to one or more target clusters, thereby improving efficiency and reducing manual intervention.

# Overview of Event Redirect

In the context of InspeXtor, the **source** refers to the node or cluster where the event occurs, while the **target** refers to the clusters where changes are applied as a result of the event. Event Redirection enables automated actions to be executed based on these events, ensuring a swift and automated response.

## Redirect Actions

Event Redirect supports a variety of actions that can be triggered when an event occurs:

1. **Webhook URL**:
   - A packet containing details of the event is sent to a specified URL.
   - Example: `https://webhook.site/abe11090-72ee-4594-b8bf-7ccabab1f8a0`

2. **Email Notification**:
   - An email is sent to a specified address with a description of the event.

3. **SMS Notification**:
   - A text message is sent to a specified mobile number with a description of the event.

4. **Shades**:
   - Adjust the position of shades to a specific value.
   - Modify the position of shades by a percentage up or down from their current position.

5. **Light - Dim Level**:
   - Automatically adjust the dim level of lights based on the event.

6. **Power Saving**:
   - Automatically ON or OFF selected Node's port power as per configuration based on the event.


## Automatic Actions

InspeXtor facilitates the automatic execution of these actions on the specified targets whenever an event occurs at the source. This automation ensures that the system can respond quickly and appropriately to changes, maintaining operational efficiency.

# How to Define an Event Redirection

Defining an Event Redirection in InspeXtor is straightforward:

1. **Navigate to Event Redirection**:
   - Go to **Events ⇒ Event Redirection** in the left sidebar.

![Image](https://github.com/AK-Khalis/mht-inx-wiki/blob/main/event-redirection/01.png)

   - A list of existing Event Redirection definitions will be displayed.

![Image](https://github.com/AK-Khalis/mht-inx-wiki/blob/main/event-redirection/02.png)

2. **Add a New Event Redirection**:
   - Press the **Add New** button.

![Image](https://github.com/AK-Khalis/mht-inx-wiki/blob/main/event-redirection/03.png)

   - A modal will appear, allowing you to define a new event redirection.

![Image](https://github.com/AK-Khalis/mht-inx-wiki/blob/main/event-redirection/er01.png)

   - Specify the **source** and the event to trigger the redirection.
   - Enable the actions that should occur when the event happens.
   - Specify **Event Time**.
   - Specify the **target** if the action involves shades or light adjustments.

![Image](https://github.com/AK-Khalis/mht-inx-wiki/blob/main/event-redirection/er02.png)

   - Event Time
     1. Any Time

![Image](https://github.com/AK-Khalis/mht-inx-wiki/blob/main/event-redirection/er03.png)

     2. Specific date

![Image](https://github.com/AK-Khalis/mht-inx-wiki/blob/main/event-redirection/er04.png)

     3. Specific date range

![Image](https://github.com/AK-Khalis/mht-inx-wiki/blob/main/event-redirection/er05.png)

     4. Exclude time

![Image](https://github.com/AK-Khalis/mht-inx-wiki/blob/main/event-redirection/er06.png)

     5. Days of week

![Image](https://github.com/AK-Khalis/mht-inx-wiki/blob/main/event-redirection/er07.png)

     6. Dusk To Dawn

![Image](https://github.com/AK-Khalis/mht-inx-wiki/blob/main/event-redirection/er08.png)


   - For shades, users can:
     - Set the shade position to a specific value.

![Image](https://github.com/AK-Khalis/mht-inx-wiki/blob/main/event-redirection/06.png)

     - Modify the shade position by a certain percentage from its current position.

![Image](https://github.com/AK-Khalis/mht-inx-wiki/blob/main/event-redirection/07.png)

   - For Power Saving:
     - Power saving module must be enabled.
     - Select target nodes for apply power saving.

![Image](https://github.com/AK-Khalis/mht-inx-wiki/blob/main/event-redirection/07_add.png)

   - Save the definition. It will now appear in the list of Event Redirections.

# How to Edit an Event Redirection

To modify an existing Event Redirection:

1. **Navigate to Event Redirection**:
   - Go to **Events ⇒ Event Redirection** in the left sidebar.

![Image](https://github.com/AK-Khalis/mht-inx-wiki/blob/main/event-redirection/01.png)

   - A list of existing Event Redirection definitions will be displayed.

![Image](https://github.com/AK-Khalis/mht-inx-wiki/blob/main/event-redirection/02.png)

2. **Edit an Event Redirection**:
   - Press the **Edit** icon on the desired definition item.

![Image](https://github.com/AK-Khalis/mht-inx-wiki/blob/main/event-redirection/08.png)

   - A modal will appear with the current event redirection details.
   - Modify the necessary parameters.

![Image](https://github.com/AK-Khalis/mht-inx-wiki/blob/main/event-redirection/er02.png)

   - Save the updated definition, which will then reflect in the list.

## How to Delete an Event Redirection

To delete an existing Event Redirection:

1. **Navigate to Event Redirection**:
   - Go to **Events ⇒ Event Redirection** in the left sidebar.

![Image](https://github.com/AK-Khalis/mht-inx-wiki/blob/main/event-redirection/01.png)

   - A list of existing Event Redirection definitions will be displayed.

![Image](https://github.com/AK-Khalis/mht-inx-wiki/blob/main/event-redirection/02.png)

2. **Delete an Event Redirection**:
   - Press the **Delete** icon on the desired definition item.

![Image](https://github.com/AK-Khalis/mht-inx-wiki/blob/main/event-redirection/10.png)

   - A confirmation modal will appear, asking for deletion confirmation.

![Image](https://github.com/AK-Khalis/mht-inx-wiki/blob/main/event-redirection/11.png)

   - Click the **Ok** button to delete the definition, which will then be removed from the list.

# Conclusion

The Event Redirect feature in InspeXtor provides a versatile and automated approach to managing cluster configurations in response to various system events. By allowing users to define specific actions that automatically trigger when events occur, InspeXtor enhances operational efficiency and minimizes the need for manual intervention. Whether it’s adjusting shades, sending notifications, or updating light dim levels, Event Redirect ensures that your system is responsive and adaptable to changing conditions.
