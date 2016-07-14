## Request Device
**Message Direction**: Sent from Server to JavaScript Client

|Attribute|Value|Example|
|:--|:--|:--|
|event|"request_device"|"request_device"|
|payload|filters array|[{<br>services: ["D312506B-72EF-4BE1-B59C-C6B1D6A266B4", "ED3E498F-C889-45CE-8B14-A97AEEEBE006"],<br>name: "Lamp",namePrefix: "Lamp"<br>}]|

## Device Found
**Message Direction**: Sent from JavaScript Client to Server

|Attribute|Value|Example|
|:--|:--|:--|
|event|"device_found"|"device_found"|
|payload|device|{<br>name: "Lamp",<br>device_id: "96z6dsg1512w1123123",<br>advertised_services: ["D312506B-72EF-4BE1-B59C-C6B1D6A266B4"]<br>manufacturer_data: "//8=",<br>tx_power: 127,<br>rssi: 127<br>}|

## Connect Device
**Message Direction**: Sent from Server to JavaScript Client

|Attribute|Value|Example|
|:--|:--|:--|
|event|"connect_device"|"connect_device"|
|payload|device_id|"96z6dsg1512w1123123"|

## Device Connected
**Message Direction**: Sent from JavaScript Client to Server

|Attribute|Value|Example|
|:--|:--|:--|
|event|"device_connected"|"device_connected"|
|payload|device_id|"96z6dsg1512w1123123"|

## Discover Service
**Message Direction**: Sent from Server to JavaScript Client

|Attribute|Value|Example|
|:--|:--|:--|
|event|"discover_service"|"discover_service"|
|payload|service|{<br>device_id: "96z6dsg1512w1123123",<br>service_uuid: "D312506B-72EF-4BE1-B59C-C6B1D6A266B4"<br>}|

## Service Found
**Message Direction**: Sent from JavaScript Client to Server

|Attribute|Value|Example|
|:--|:--|:--|
|event|"service_found"|"service_found"|
|payload|service|{<br>device_id: "96z6dsg1512w1123123",<br>service_uuid: "D312506B-72EF-4BE1-B59C-C6B1D6A266B4"<br>}|

## Discover Characteristic
**Message Direction**: Sent from Server to JavaScript Client

|Attribute|Value|Example|
|:--|:--|:--|
|event|"discover_characteristic"|"discover_characteristic"|
|payload|characteristic|{<br>device_id: "96z6dsg1512w1123123",<br>service_uuid: "D312506B-72EF-4BE1-B59C-C6B1D6A266B4",<br>characteristic_uuid: "713D0103-503E-4C75-BA94-3148F18D941E"<br>}|

## Discover Characteristic
**Message Direction**: Sent from Server to JavaScript Client

|Attribute|Value|Example|
|:--|:--|:--|
|event|"discover_characteristic"|"discover_characteristic"|
|payload|characteristic|{<br>device_id: "96z6dsg1512w1123123",<br>service_uuid: "D312506B-72EF-4BE1-B59C-C6B1D6A266B4",<br>characteristic_uuid: "713D0103-503E-4C75-BA94-3148F18D941E"<br>}|

## Characteristic Found
**Message Direction**: Sent from JavaScript Client to Server

|Attribute|Value|Example|
|:--|:--|:--|
|event|"characteristic_found"|"characteristic_found"|
|payload|characteristic|{<br>device_id: "96z6dsg1512w1123123",<br>service_uuid: "D312506B-72EF-4BE1-B59C-C6B1D6A266B4",<br>characteristic_uuid: "713D0103-503E-4C75-BA94-3148F18D941E"<br>}|

## Start Notifications
**Message Direction**: Sent from Server to JavaScript Client

|Attribute|Value|Example|
|:--|:--|:--|
|event|"start_notifications"|"start_notifications"|
|payload|characteristic|{<br>device_id: "96z6dsg1512w1123123",<br>service_uuid: "D312506B-72EF-4BE1-B59C-C6B1D6A266B4",<br>characteristic_uuid: "713D0103-503E-4C75-BA94-3148F18D941E"<br>}|

## Notifications Started
**Message Direction**: Sent from JavaScript Client to Server

|Attribute|Value|Example|
|:--|:--|:--|
|event|"notifications_started"|"notifications_started"|
|payload|characteristic|{<br>device_id: "96z6dsg1512w1123123",<br>service_uuid: "D312506B-72EF-4BE1-B59C-C6B1D6A266B4",<br>characteristic_uuid: "713D0103-503E-4C75-BA94-3148F18D941E"<br>}|

## Stop Notifications
**Message Direction**: Sent from Server to JavaScript Client

|Attribute|Value|Example|
|:--|:--|:--|
|event|"stop_notifications"|"stop_notifications"|
|payload|characteristic|{<br>device_id: "96z6dsg1512w1123123",<br>service_uuid: "D312506B-72EF-4BE1-B59C-C6B1D6A266B4",<br>characteristic_uuid: "713D0103-503E-4C75-BA94-3148F18D941E"<br>}|

## Notifications Stopped
**Message Direction**: Sent from JavaScript Client to Server

|Attribute|Value|Example|
|:--|:--|:--|
|event|"notifications_stopped"|"notifications_stopped"|
|payload|characteristic|{<br>device_id: "96z6dsg1512w1123123",<br>service_uuid: "D312506B-72EF-4BE1-B59C-C6B1D6A266B4",<br>characteristic_uuid: "713D0103-503E-4C75-BA94-3148F18D941E"<br>}|

## Notification Received
**Message Direction**: Sent from JavaScript Client to Server

|Attribute|Value|Example|
|:--|:--|:--|
|event|"notification_received"|"notification_received"|
|payload|characteristic|{<br>device_id: "96z6dsg1512w1123123",<br>service_uuid: "D312506B-72EF-4BE1-B59C-C6B1D6A266B4",<br>characteristic_uuid: "713D0103-503E-4C75-BA94-3148F18D941E",<br>characteristic_value: "q94S"<br>}|

## Read Characteristic Value
**Message Direction**: Sent from Server to JavaScript Client

|Attribute|Value|Example|
|:--|:--|:--|
|event|"read_characteristic_value"|"read_characteristic_value"|
|payload|characteristic|{<br>device_id: "96z6dsg1512w1123123",<br>service_uuid: "D312506B-72EF-4BE1-B59C-C6B1D6A266B4",<br>characteristic_uuid: "713D0103-503E-4C75-BA94-3148F18D941E"<br>}|

## Characteristic Value Read
**Message Direction**: Sent from JavaScript Client to Server

|Attribute|Value|Example|
|:--|:--|:--|
|event|"characteristic_value_read"|"characteristic_value_read"|
|payload|characteristic_value|{<br>device_id: "96z6dsg1512w1123123",<br>service_uuid: "D312506B-72EF-4BE1-B59C-C6B1D6A266B4",<br>characteristic_uuid: "713D0103-503E-4C75-BA94-3148F18D941E",<br>characteristic_value: "q94S"<br>}|

## Write Characteristic Value
**Message Direction**: Sent from Server to JavaScript Client

|Attribute|Value|Example|
|:--|:--|:--|
|event|"write_characteristic_value"|"write_characteristic_value"|
|payload|characteristic_value|{<br>device_id: "96z6dsg1512w1123123",<br>service_uuid: "D312506B-72EF-4BE1-B59C-C6B1D6A266B4",<br>characteristic_uuid: "713D0103-503E-4C75-BA94-3148F18D941E",<br>characteristic_value: "q94S"<br>}|

## Characteristic Value Written
**Message Direction**: Sent from JavaScript Client to Server

|Attribute|Value|Example|
|:--|:--|:--|
|event|"characteristic_value_written"|"characteristic_value_written"|
|payload|characteristic_value|{<br>device_id: "96z6dsg1512w1123123",<br>service_uuid: "D312506B-72EF-4BE1-B59C-C6B1D6A266B4",<br>characteristic_uuid: "713D0103-503E-4C75-BA94-3148F18D941E",<br>characteristic_value: "q94S"<br>}|

## Disconnect Device
**Message Direction**: Sent from Server to JavaScript Client

|Attribute|Value|Example|
|:--|:--|:--|
|event|"disconnect_device"|"disconnect_device"|
|payload|device_id|"96z6dsg1512w1123123"|

## Device Disconnected
**Message Direction**: Sent from JavaScript Client to Server

|Attribute|Value|Example|
|:--|:--|:--|
|event|"device_disconnected"|"device_disconnected"|
|payload|device_id|"96z6dsg1512w1123123"|

## Error Handling
**Message Direction**: Sent from JavaScript Client to Server

|Attribute|Value|Example|
|:--|:--|:--|
|event|"error"|"error"|
|payload|error|{<br>error_reason: "Characteristic not found",<br>error_code: 11,<br>failed_event: "discover_characteristic",<br>event_payload: {<br>  device_id: "96z6dsg1512w1123123",<br>  service_uuid: "D312506B-72EF-4BE1-B59C-C6B1D6A266B4",<br>  characteristic_uuid: "713D0103-503E-4C75-BA94-3148F18D941E"<br>}<br>}|
