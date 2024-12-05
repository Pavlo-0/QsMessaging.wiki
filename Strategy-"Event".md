# Strategy "Event"

Messages sent to recipients have an expiration. If the queue exists (created by the recipient upon startup) and the consumer is able to process the message immediately, the message will be delivered. Otherwise, the message will be erased and lost without any notification.

`qsMessaging.SendEventAsync(myEvent)`

Event Consumer:

Each EventConsumer has its own dedicated queue, which remains active as long as the service (connection) is alive. Every EventConsumer receives messages from its own queue.

If multiple EventConsumers are registered, each will receive and process the message independently, as they each have their own separate queue.

The queue persists as long as there is an active consumer. If the service is temporarily unavailable, the queue for that consumer will be removed, and any new events will not be delivered until the consumer is available again.


` public class EventHandler : IQsEventHandler<MyEvent>`   
` {`   
`     public Task<bool> Consumer(MyEvent myEvent)`   
`     {`   
`         //My Code here`   
`         return Task.FromResult(true);`   
`     }`   
` }`   

Consumer: [IQsEventHandler Interface](https://github.com/Pavlo-0/QsMessaging/wiki/IQsEventHandler-Interface)   

![image](https://github.com/user-attachments/assets/fe73ab55-fdf8-4755-9382-82b9c1c5deee)

## When to Use:
To notify another service about an internal event that is non-critical, can be skipped, or will be repeated in subsequent events.
