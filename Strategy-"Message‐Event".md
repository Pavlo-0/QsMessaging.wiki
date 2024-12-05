# Strategy "Message-Event"

Messages sent to recipients do not have an expiration. If the queue exists (created by the recipient upon startup), the message will remain in the queue until it is consumed. Once a consumer processes the message, it is removed from the queue. However, if the queue is deleted or expired, all messages in it will be lost without any notification.

`qsMessaging.SendMessageAsync(myMessage)`

Event Consumer:

Each EventConsumer has its own dedicated queue, which remains active as long as the service (connection) is alive. Every EventConsumer receives messages from its own queue.

If multiple EventConsumers are registered, each will receive and process the message independently, as they each have their own separate queue.

The queue persists as long as there is an active consumer. If the service is temporarily unavailable, the queue for that consumer will be removed, and all messages in it will be lost.


` public class EventHandler : IQsEventHandler<MyMessage>`   
` {`   
`     public Task<bool> Consumer(MyMessage myMessage)`   
`     {`   
`         //My Code here`   
`         return Task.FromResult(true);`   
`     }`   
` }`   

Consumer: [IQsEventHandler Interface](https://github.com/Pavlo-0/QsMessaging/wiki/IQsEventHandler-Interface)   

![image](https://github.com/user-attachments/assets/3854d5e9-346b-470c-8bc4-e85ca14a01ee)

## When to Use:
To notify another service about an internal event that is relevant only at the moment. If the service is inactive, this information is not critical and can be retrieved later when the service is back online.

