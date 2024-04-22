# InspeXtor Communication Architecture

## On-premise InspeXtor Instance:

An **Instance** represents a singular unit within the InspeXtor system, whether it serves a residential or business setting. The On-premise instance orchestrates the connection of various Devices (e.g., Lights, Shades, RGBW) and Sensors (e.g., Motion sensor, Steinel, O3 sensor) within the client's location.

![Image](https://github.com/AK-Khalis/mht-inx-wiki/blob/main/comm-arch/Design.png)

## Cloud InspeXtor Instance:

Each On-premise instance is linked with a common cloud computing infrastructure referred to as **Cloud InspeXtor**. This cloud instance manages subscriptions and expiration for On-premise instances.

![Image](https://github.com/AK-Khalis/mht-inx-wiki/blob/main/comm-arch/cloud_onpremise.png)

## Communications between On-premise and Cloud InspeXtor Instances:

Communication between On-premise and Cloud InspeXtor instances occurs continuously, employing various methods depending on specific settings. This documentation outlines the communication settings and diverse communication types:

### 1. Registering and Deregistering an On-premise Instance:

- **On-premise Process**:
  - Upon registration request from the On-premise, backend processes the user request.
  - Backend sends a request to `CommonFunction::send_packet_to_python()` with the packet as a parameter.
  - Log data is created in table `pmi_instance_to_cloud_log`, utilizing the log primary key ID for status verification.
  - Connection is established with the Python web socket `127.0.0.1:9998` to pass data.
  - Python web socket accepts and processes the data.
  - Python establishes connection with AWS IoT Core via MQTT protocol and publishes to AWS topic `inx/activate`.
  - System waits for response from the cloud upon successful publish.

- **AWS IoT Process**:
  - AWS IoT Core subscribes to the topic `inx/activate`.
  - AWS IoT Core republishes the packet to topic `inx/activate/cloud`.

- **Cloud InspeXtor Process**:
  - Cloud subscribes to topic `inx/activate/cloud`.
  - Packet is sent to PHP processor `bgprocs/processActivateInstance.php`.
  - Result data is returned to On-premise through AWS topic `inx/<ContractId>/activate`.

![Image](https://github.com/AK-Khalis/mht-inx-wiki/blob/main/comm-arch/InspeXtor_Activate.png)

### 2. Ping Procedure:

- **On-premise Process**:
  - JSON data is prepared and published to AWS IoT Core through MQTT every 60 seconds.
  - After successful publish, wait for cloud response by subscribing to topic `inx/<Contract ID>/ping`.

- **AWS IoT Process**:
  - AWS IoT Core subscribes to the topic `inx/ping`.
  - AWS IoT Core republishes the packet to topic `inx/ping/cloud`.

- **Cloud InspeXtor Process**:
  - Cloud subscribes to topic `inx/ping/cloud`.
  - Packet is sent to PHP processor `bgprocs/processPingCloud.php`.
  - Result data is returned to On-premise through AWS topic `inx/<ContractId>/ping`.

![Image](https://github.com/AK-Khalis/mht-inx-wiki/blob/main/comm-arch/InspeXtor_ping.png)

### 3. Database Synchronization from On-premise to Cloud:

- **Database Change Query Builder**:
  - Processes DDL queries and tables priority to create changed queries SQL file and compress it as a zip.
  
- **Send to Cloud through MQTT**:
  - Two processes: Structure and High priority data sender, and Low priority data sender.

![Image](https://github.com/AK-Khalis/mht-inx-wiki/blob/main/comm-arch/INX_DataSync.png)

### 4. Sending Control Messages from Cloud to On-premise:

- **Cloud Process**:
  - Commands and manipulations from UI are sent to Cloud backend.
  - Cloud prepares packet with corresponding Contract ID and sends it to Python processor.
  - Python connects to AWS IoT Core through MQTT protocol and publishes to AWS topic `inx/<Contract ID of On-Premise>/action`.

- **On-premise Process**:
  - Accepts packet from AWS IoT Core with topic `inx/<Contract ID of On-Premise>/action`.
  - Sends packet to PHP processor `bgprocs/processCloudRequest.php`.
  - Returns result data to On-premise through AWS topic `inx/instance/return`.

![Image](https://github.com/AK-Khalis/mht-inx-wiki/blob/main/comm-arch/INX_CloudToOnprem.png)

### 5. Sending Control Messages from Mobile Application to On-premise:

- **Cloud Process**:
  - Commands and manipulations from Mobile Application are sent to Cloud backend.
  - Cloud prepares packet with corresponding Contract ID and sends it to Python processor.
  - Python connects to AWS IoT Core through MQTT protocol and publishes to AWS topic `inx/<Contract ID of On-Premise>/action`.

- **On-premise Process**:
  - Accepts packet from AWS IoT Core with topic `inx/<Contract ID of On-Premise>/action`.
  - Sends packet to PHP processor `bgprocs/processCloudRequest.php`.
  - Returns result data to On-premise through AWS topic `inx/instance/return`.

![Image](https://github.com/AK-Khalis/mht-inx-wiki/blob/main/comm-arch/INX_MobileToOnprem.png)
