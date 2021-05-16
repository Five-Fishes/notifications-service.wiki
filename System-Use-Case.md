## Email Notification Service
### Synchronous Email Notification
Server Direct call to Notification Service to send Email directly and get results
- Send Plain Text Email
- Send Email with Attachments/Files
- Send Email with Images (In Message Body)
- Send HTML Text Email
- Email Result Audit (DB)

### Message send with Asynchronous via Message Queue
Use Message Broker like Pub/Sub or Kafka for queueing the message

### Message send with Asynchronous via Thread
Not necessary to have

_Quick Solution to have a better performance but is not better than via MQ_

## SMS Notification Service
Send Notification Message to User via SMS

_Depend on Usage in Future_