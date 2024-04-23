# InspeXtor Communication Architecture

## On-premise InspeXtor Instance:

An **Instance** represents a singular unit within the InspeXtor system, whether it serves a residential or business setting. The On-premise instance orchestrates the connection of various Devices (e.g., Lights, Shades, RGBW) and Sensors (e.g., Motion sensor, Steinel, O3 sensor) within the client's location.

![Image](https://github.com/AK-Khalis/mht-inx-wiki/blob/main/comm-arch/Design.png)

## Cloud InspeXtor Instance:

Each On-premise instance is linked with a common cloud computing infrastructure referred to as **Cloud InspeXtor**. This cloud instance manages subscriptions and expiration for On-premise instances.

![Image](https://github.com/AK-Khalis/mht-inx-wiki/blob/main/comm-arch/cloud_onpremise.png)

## Communications between On-premise and Cloud InspeXtor Instances:

Communication between On-premise and Cloud InspeXtor instances occurs continuously, employing various methods depending on specific settings. This documentation outlines the communication settings and diverse communication types:

## 1. Registering and Deregistering an On-premise Instance:

### On-premise:

1. **User Request Handling**:
   - User request is received from the On-premise system and processed in the backend.

2. **Backend Processing**:
   - Backend sends a request to `CommonFunction::send_packet_to_python()` with the packet containing necessary details.
   - A log data entry is created in the `pmi_instance_to_cloud_log` table, utilizing the log primary key ID for status verification.

3. **Socket Connection**:
   - Connects to the Python web socket `127.0.0.1:9998` and passes the data to the socket.

4. **Python Processing**:
   - Python web socket `127.0.0.1:9998` accepts and processes the data in a threaded manner.

5. **AWS IoT Core Connection**:
   - Python establishes a connection with the AWS IoT Core through the MQTT protocol.
   - Publishes to the AWS topic `inx/activate`.
   - If the connection or publish fails, it retries up to 3 times before returning the status as success or failed.

### AWS IoT:

- **Subscription**:
  - AWS IoT Core subscribes to the topic `inx/activate`.
- **Republishing**:
  - AWS IoT Core republishes the packet to the topic `inx/activate/cloud`.

### Cloud InspeXtor:

- **Subscription**:
  - Cloud InspeXtor subscribes to the topic `inx/activate/cloud`.
- **Processing**:
  - Packet is sent to the PHP processor `bgprocs/processActivateInstance.php`.
- **Response**:
  - Result data is returned to On-premise through the AWS topic `inx/<ContractId>/activate`.

#### Screens:
- `aws-cloudsync-socket-proc` (Script: `AwsCloudSyncSocketProcess.sh`)
- `aws-cloudsync-subscribe-proc` (Script: `AwsCloudSyncSubscribeProcess.sh`)

#### JSON Data:

For activation:

- **JSON Data Preparation**:
    ```json
    {
        "c":"Sync",
        "a":"activate",
        "instanceId":"<InstanceID>",
        "instancePass": "<Instance Password>",
        "contractID" : "<Instance Contract ID>",
        "type" : "<Instance Type>",
        "name" : "<Instance Name>",
        "location" : "<Instance Location>",
        "phone" : "<Instance Phone>",
        "ta" : "activate"
    }


### Deregistration Process

#### On-premise:

For deactivation:

- **JSON Data Preparation**:
    ```json
    {
        "c":"Sync",
        "a":"deregisterInstanceAction",
        "instanceId":"<InstanceID>",
        "instancePass": "<Instance Password>",
        "contractID" : "<Instance Contract ID>",
        "type" : "<Instance Type>",
        "name" : "<Instance Name>",
        "location" : "<Instance Location>",
        "phone" : "<Instance Phone>",
        "ta" : "activate"
    }

1. **User Request Handling**:
   - User request for deregistration is received from the On-premise system and processed in the backend.

2. **Backend Processing**:
   - Similar to registration, backend sends a request to `CommonFunction::send_packet_to_python()` with the packet containing necessary details.
   - Log data entry is created in the `pmi_instance_to_cloud_log` table.

3. **Socket Connection**:
   - Connects to the Python web socket `127.0.0.1:9998` and passes the data to the socket.

4. **Python Processing**:
   - Python web socket `127.0.0.1:9998` accepts and processes the data in a threaded manner.

5. **AWS IoT Core Connection**:
   - Python establishes a connection with the AWS IoT Core through the MQTT protocol.
   - Publishes to the AWS topic `inx/activate` with the appropriate payload for deregistration.

#### AWS IoT:

- **Subscription**:
  - AWS IoT Core subscribes to the topic `inx/activate`.

- **Republishing**:
  - AWS IoT Core republishes the packet to the topic `inx/activate/cloud`.

#### Cloud InspeXtor:

- **Subscription**:
  - Cloud InspeXtor subscribes to the topic `inx/activate/cloud`.
- **Processing**:
  - Packet is sent to the PHP processor `bgprocs/processActivateInstance.php`.
- **Response**:
  - Result data is returned to On-premise through the AWS topic `inx/<ContractId>/activate`.

#### Screens:
- `aws-cloudsync-socket-proc` (Script: `AwsCloudSyncSocketProcess.sh`)
- `aws-cloudsync-subscribe-proc` (Script: `AwsCloudSyncSubscribeProcess.sh`)

![Image](https://github.com/AK-Khalis/mht-inx-wiki/blob/main/comm-arch/InspeXtor_Activate.png)

## 2. Ping Procedure:

The Ping procedure is a continuous backend process used to check the connection existence between the on-premise and cloud InspeXtor. This process operates based on the setting of the CLOUD_CONNECT module.

### Ping Sending

#### On-premise:

- **JSON Data Preparation**:
  ```json
  {
    "contract_id": "<Contract ID>",
    "time": "<Current time>"
  }

- **Topic**: `inx/ping`
- **Scripts**: `inx_aws_iot/inx_socket.py` and `inx_aws_iot/publish.py`

1. After successful publish, wait for the cloud response by MQTT subscribing to the topic `inx/<Contract ID>/ping`.
2. The message is sent to the PHP processor `bgprocs/processPingResponse.php` through a post method from Python in `inx_aws_iot/pahosub.py` (function: `send_pkt_to_php()`).
3. Update the response from the cloud to On-premise InspeXtor.

#### Screens:
- `aws-cloudsync-ping-proc` (Script: `AwsCloudSyncPingProcess.sh`)
- `aws-cloudsync-subscribe-proc` (Script: `AwsCloudSyncSubscribeProcess.sh`)

### In AWS IoT:

- AWS IoT Core subscribes to the topic `inx/ping`.
- AWS IoT Core republishes the packet to the topic `inx/ping/cloud`.

### In Cloud InspeXtor:

- Cloud subscribes to the topic `inx/ping/cloud` in `inx_aws_iot/pahosub.py`.
- Send packet to the PHP processor `bgprocs/processPingCloud.php` in `inx_aws_iot/pahosub.py` (function: `send_pkt_to_php()`).
- After processing the result data, return to On-premise through the AWS topic `inx/<ContractId>/ping`.

![Image](https://github.com/AK-Khalis/mht-inx-wiki/blob/main/comm-arch/InspeXtor_ping.png)

### 3. Database Synchronization from On-premise to Cloud:

Database synchronization is a continuous backend process to send database changes from on-premise to cloud InspeXtor, which operates based on the existence of the CLOUD_CONNECT module.

### Process Overview

The database synchronization involves two main processes:

1. **Database Change Query Builder**: This process creates changed SQL queries files and compresses them into a ZIP file.
2. **Sending to Cloud through MQTT**: The compressed files are sent to the cloud using MQTT.

#### 1. Database Change Query Builder

The database builder consists of three different and independent processes to build database records for the cloud based on DDL queries and table priorities.

##### a. Database Structure Query Builder

- **On-premise**:
  - Screens: `proc-db-struct-hp-builder` (Script: `DBSyncHPStructQueryBuilder.sh`)
  - PHP Script: `bgprocs/procSyncDBStructureBuilder.php`
  - Checks for any database DDL changes every 120 seconds.
  - If any change is found, it creates an SQL file named `<timestamp>_S_H_<Contract ID>_compare.sql` under the directory `dbdiff/DataSyncFolder/`.
  - The file is then compressed as a ZIP file and stored in `dbdiff/DataSyncFolder/ZipFile/`.

##### b. High Priority Data Query Builder

- **On-premise**:
  - Screens: `proc-db-data-hp-builder` (Script: `DBSyncHPDataQueryBuilder.sh`)
  - PHP Script: `bgprocs/procSyncDBHDataBuilder.php`
  - Checks for any database data changes every 60 seconds.
  - If any change is found, it creates an SQL file named `<timestamp>_D_H_<Contract ID>_compare.sql` under the directory `dbdiff/DataSyncFolder/`.
  - The file is then compressed as a ZIP file and stored in `dbdiff/DataSyncFolder/ZipFile/`.

##### c. Low Priority Data Query Builder

- **On-premise**:
  - Screens: `proc-db-data-lp-builder` (Script: `DBSyncLPDataQueryBuilder.sh`)
  - PHP Script: `bgprocs/procSyncDBLDataBuilder.php`
  - Checks for any database DDL changes every 300 seconds.
  - If any change is found, it creates an SQL file named `<timestamp>_D_L_<Contract ID>_compare.sql` under the directory `dbdiff/DataSyncFolder/`.
  - The file is then compressed as a ZIP file and stored in `dbdiff/DataSyncFolder/ZipFile/`.

#### 2. Sending to Cloud through MQTT

The database sender consists of two different and independent processes to send database records to the cloud based on priority.

##### a. Structure and High Priority Data Sender

- **On-premise**:
  - Screens: `proc-db-hp-sender` (Script: `DBSyncHPQueriesSender.sh`)
  - Python Scripts: `inx_aws_iot/sync_high_sender.py`, `inx_aws_iot/publishdbfile.py`
  - Sends zipped structure queries and high-priority data files to the cloud.

- **In Cloud InspeXtor**:
  - Processes received packets from the topic `inx/<Contract ID>/send_sync_query_high`.
  - Sends packets to the PHP processor `bgprocs/procSyncDBStructureProcessor.php`.
  - Unzips the file, and runs SQL queries in the cloud.

##### b. Low Priority Data Sender

- **On-premise**:
  - Screens: `proc-db-lp-sender` (Script: `DBSyncLPQueriesSender.sh`)
  - Python Scripts: `inx_aws_iot/sync_low_sender.py`, `inx_aws_iot/publishdbfile.py`
  - Sends zipped structure queries and high-priority data files to the cloud.

- **In Cloud InspeXtor**:
  - Processes received packets from the topic `inx/<Contract ID>/send_sync_query_low`.
  - Sends packets to the PHP processor `bgprocs/procSyncDBStructureProcessor.php`.
  - Unzips the file, and runs SQL queries in the cloud.

![Image](https://github.com/AK-Khalis/mht-inx-wiki/blob/main/comm-arch/INX_DataSync.png)

## 4. Sending Control Messages from Cloud to On-premise:

- **Cloud Process**:
  - Commands and manipulations from UI are sent to Cloud backend.
  - Cloud prepares packet with corresponding Contract ID and sends it to Python processor.
  - Python connects to AWS IoT Core through MQTT protocol and publishes to AWS topic `inx/<Contract ID of On-Premise>/action`.

- **On-premise Process**:
  - Accepts packet from AWS IoT Core with topic `inx/<Contract ID of On-Premise>/action`.
  - Sends packet to PHP processor `bgprocs/processCloudRequest.php`.
  - Returns result data to On-premise through AWS topic `inx/instance/return`.

![Image](https://github.com/AK-Khalis/mht-inx-wiki/blob/main/comm-arch/INX_CloudToOnprem.png)

## 5. Sending Control Messages from Mobile Application to On-premise:

- **Cloud Process**:
  - Commands and manipulations from Mobile Application are sent to Cloud backend.
  - Cloud prepares packet with corresponding Contract ID and sends it to Python processor.
  - Python connects to AWS IoT Core through MQTT protocol and publishes to AWS topic `inx/<Contract ID of On-Premise>/action`.

- **On-premise Process**:
  - Accepts packet from AWS IoT Core with topic `inx/<Contract ID of On-Premise>/action`.
  - Sends packet to PHP processor `bgprocs/processCloudRequest.php`.
  - Returns result data to On-premise through AWS topic `inx/instance/return`.

![Image](https://github.com/AK-Khalis/mht-inx-wiki/blob/main/comm-arch/INX_MobileToOnprem.png)
