QueueOne Makes Cloud Notification, SMS and Email communication to users/customers and partners on various events occur within the platform. Real-time communication is a key differentiator and important USP (Unique Selling Proposition) of QueueOne. To make the communication process simpler and easy to achieve created helper components with the platform which simplifies the implementation. 

**End-User / Customer Communication Scenarios** 

Each Customer joining in the platform will be communicated via Cloud Notifications with or without SMS and Email communication. Communications types are classified as,

    * User Subscription to Queue
    * User Transaction related to Queue
    * User specific

and Communication message types are classified as,

    * Notice 
    * Data
    * Other

Communications are made from the platform on various scenarios like,

| Sno |               Intent                       |   Scope    | Type	|   	|   	|
|-----|--------------------------------------------|------------|-------|---	|---	|
|  1  | queueone-user-walkin-welcome-sms           |   User     | SMS 	|   	|   	|
|  2  | queueone-user-join-in-queue                |   User     | PUSH	|   	|   	|
|  3  | queueone-user-leves-from-queue             |   User     | PUSH	|   	|   	|
|  4  | queueone-user-checked-in-queue             |   User     | PUSH	|   	|   	|  
|  5  | queueone-user-noticed-for-queue            |   User     | PUSH	|   	|   	|
|  6  | queueone-user-waittime-proposal-accepted   |   User     | PUSH	|   	|   	|
|  7  | queueone-user-waittime-proposal-rejected   |   User     | PUSH	|   	|   	|
|  8  | queueone-user-marked-no-show-queue         |   User     | PUSH	|   	|   	|
|  9  | queueone-user-exited-by-provider           |   User     | PUSH	|   	|   	|
|  10 | queueone-user-queue-stopped-for-break      |   User     | PUSH	|   	|   	|
|  11 | queueone-user-queue-resumed-from-break     |   User     | PUSH	|   	|   	|
|  12 | queueone-user-queue-position-changed       |   User     | PUSH	|   	|   	|
|  13 | queue_stopped                              |   Queue   	| TOPIC	|   	|   	|
|  14 | queue_paused                               |   Queue   	| TOPIC	|   	|   	|
|  15 | queue_started                              |   Queue   	| TOPIC	|   	|   	|
|  16 | queue_resumed                              |   Queue   	| TOPIC	|   	|   	|

1. **queueone-user-walkin-welcome-sms** : SMS Communication will be sent to the user when they are added as Walk-In to the Queue.
2. **queueone-user-join-in-queue** : Push Notification Comms :  
3. **queueone-user-leves-from-queue** : Push Notification Comms :
4. **queueone-user-checked-in-queue** : Push Notification Comms :
5. **queueone-user-noticed-for-queue** : Push Notification Comms :
6. **queueone-user-waittime-proposal-accepted** : Push Notification Comms :
7. **queueone-user-waittime-proposal-rejected** : Push Notification Comms :
8. **queueone-user-marked-no-show-queue** : Push Notification Comms :
9. **queueone-user-exited-by-provider** : Push Notification Comms :
10. **queueone-user-queue-stopped-for-break** : Push Notification Comms :
11. **queueone-user-queue-resumed-from-break** : Push Notification Comms :
12. **queueone-user-queue-position-changed** : Push Notification Comms :
13. **queue_stopped** : Topic Notification Comms :
14. **queue_paused** : Topic Notification Comms :
15. **queue_started** : Topic Notification Comms :
16. **queue_resumed** : Topic Notification Comms :

