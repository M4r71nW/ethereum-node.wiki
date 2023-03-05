_Reference_

 Staking Page  | ![image](https://user-images.githubusercontent.com/82385103/213937915-ee78d1e8-835b-47be-997e-3f32a5709189.png) |  Node Page  | ![image](https://user-images.githubusercontent.com/82385103/213937943-d4ec5a39-535f-4aed-8a6c-64333ff708fc.png)
--- | --- | --- | --- 

## Alerts 
<br>

🟡 YELLOW | for things to keep in mind / reminders / security notes

🟠 ORANGE | for things to take care of immediately preferable / or in the near future

🔴 RED | Alert / something about the node is probably not working because of this or in connection with it.

<br>

## Notifications
<br>

🟢 GREEN | Positive Notifications 


## Categories

* Machine
* Stereum
* Client/Service
* Validator

<br>

----

## List of Planned Notifications 

 Color | Category | Extra Text | "Name" |  Value Displayed | Icon | Condition | Click
--- | --- | --- | --- | --- | --- | --- | ---
🟢 | STEREUM | AVAILABLE | NODE UPDATE  | "Version Number" | <img src="https://user-images.githubusercontent.com/82385103/213938127-fe035269-c285-4476-9250-cad95927ea1e.png" width = "50" height = "50"/>| Stereum Node Update available | OPENS UPDATE MODEL
🟢 | CLIENT / SERVICE | AVAILABLE | ["SERIVCE/CLIENT NAME"] UPDATE | "Version Number" | SERVICE DEPENDING (o.o) "Circle Icons" - Services / Clients | Service/Client Update available | OPENS UPDATE MODEL
🟡 | MACHINE | ATTENTION | STORAGE GETTING LOW | "Current Free Storage" | <img src="https://user-images.githubusercontent.com/82385103/213938578-726c9442-c4a0-4009-8b37-2593729d5381.png" width="50" height="50"/>| Condition: less than 200 GB  | OPENS CONTROL PAGE
🟠 | MACHINE  | WARNING | STORAGE LOW | "Current Free Storage" | <img src="https://user-images.githubusercontent.com/82385103/213938578-726c9442-c4a0-4009-8b37-2593729d5381.png" width="50" height="50"/>| Condition: less than 150 GB  | OPENS CONTROL PAGE
🔴 | MACHINE  | CRITICAL WARNING | STORAGE VERY LOW | "Current Free Storage" | <img src="https://user-images.githubusercontent.com/82385103/213938578-726c9442-c4a0-4009-8b37-2593729d5381.png" width="50" height="50"/>| Condition: less than 100 GB  | OPENS CONTROL PAGE
🟡 | MACHINE  | ATTENTION  | HIGH RAM USAGE | "Current RAM Percentage Used" | <img src="https://user-images.githubusercontent.com/82385103/213938914-1f0e19f3-a055-4370-b4a3-32f510a1da85.png" width="50" height="50"/>| Condition: more than 85% RAM in use  | OPENS CONTROL PAGE
🟠 | MACHINE  | WARNING | VERY HIGH RAM USAGE | "Current RAM Percentage Used" | <img src="https://user-images.githubusercontent.com/82385103/213938914-1f0e19f3-a055-4370-b4a3-32f510a1da85.png" width="50" height="50"/>| Condition: more than 95% RAM in use  | OPENS CONTROL PAGE
🟡 |  CLIENT / SERVICE | ATTENTION | RPC Point | STATUS: OPEN | <img src="https://user-images.githubusercontent.com/82385103/213939176-cd2c9f09-9c69-4a41-9df4-1e5d59b79a33.png" width="50" height="50"/>| Condition: RPC Endpoint Port Open  | OPENS CONTROL PAGE
🔴 |  CLIENT / SERVICE | CRITICAL WARNING | No Fee Recipient Set | "Name of Validator Client which is missing Block Fee Recipient" | VALIDATOR CLIENT DEPENDING (o.o) "Circle Icons" | Condition: Validator Key imported in Validator Client but no Fee Recipient Set  | OPENS VALIDATOR CLIENT SETTINGS IN QUESTION
🔴 |  VALIDATOR | CRITICAL WARNING | Legacy Withdrawal Address Used! | "Validator Pubic Key" | <img src="https://user-images.githubusercontent.com/82385103/213939918-20621031-caef-4a5e-976d-9e1c7b3bb2ff.png" width="50" height="50"/> | Condition:  Validator Key is using a legacy withdrawal credential (0x00) instead of  0x01 credentials | OPENS PAGE EXPLAINING THE CHANGES 


<br>

## (Default) Mobile Notifications

Color | ALERT | CONDITION 
--- | --- | --- 
🟡| STORAGE GETTING LOW! | Less than 200 GB available
🟠| STORAGE LOW! | Less than 150 GB available
🔴| STORAGE VERY LOW! |  Less than 100 GB available
🟡| HIGH RAM USAGE | More than 85% RAM in use
🟠| VERY HIGH RAM USAGE | More than 95% RAM in use 



<br>
<br>

Proposed
-------
 
 
Color | Category | Extra Text | "Name" |  Value Displayed | Icon | Condition | Click
--- | --- | --- | --- | --- | --- | --- | ---
🟢 | VALIDATOR | Congratulations | First Attestation | "Epoch Number" | <img src="https://user-images.githubusercontent.com/82385103/213939918-20621031-caef-4a5e-976d-9e1c7b3bb2ff.png" width="50" height="50"/> | Condition: First Attestation after New Setup   | 
🔴 | VALIDATOR  | CRITICAL WARNING| Attestation Missed | "Epoch Number" | <img src="https://user-images.githubusercontent.com/82385103/213939918-20621031-caef-4a5e-976d-9e1c7b3bb2ff.png" width="50" height="50"/>  | Condition: A key missed an attestation  |
🟢 | VALIDATOR  | Congratulations | Block Produced | "Epoch Number" | | Condition: Your node got to successfully produce a block   |
🔴 | VALIDATOR  | CRITICAL WARNING | Block Missed | "Epoch Number" | | Condition: A key missed an attestation  |
🟢 | VALIDATOR  | Congratulations | Start Sync Committee Duty | "Epoch Number" | | Condition: Became part of Sync Committee  | 
🟢 | VALIDATOR  | Count the rewards | End Sync Committee Duty | "Epoch Number" |  | Condition: Stopped being part of Sync Committee  | 
🔴 | VALIDATOR  | CRITICAL WARNING | Missed Sync Committee Duty | "Epoch Number" | 
🔴 | STEREUM  | CRITICAL WARNING | Task Failed | Click to Open | <img src="https://user-images.githubusercontent.com/82385103/213940091-84b9af98-30ac-4732-af5e-f4263fc70085.png" width="50" height="50"/>  | Condition:  When Task Manager Throws an Error with a subtask | Open Subtask 
🔴 |  CLIENT / SERVICE  | CRITICAL WARNING | Synchronization Error | Click to Open | <img src="https://user-images.githubusercontent.com/82385103/202511351-db51916c-f035-4f8c-9b3a-efa7daaa7142.gif" width="50" height="50"/> | Condition: Whenever there is an error with synchronization (as specified for Synchronisation Widget) | Open Control Page




