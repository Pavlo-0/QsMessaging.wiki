# Strategy "Message"

Messages sent to recipients do not have an expiration. If the queue exists (created by the recipient upon startup), the message will remain in the queue until it is consumed. Once a consumer processes the message, it will be removed from the queue.

`qsMessaging.SendMessageAsync(myMessage)`

Message Consumer:

The Message Consumer retrieves messages from the queue. If multiple Message Consumers are registered, only one of them will process each message, meaning all consumers share the same queue.

The queue will persist regardless of the presence of an active consumer. If your service is temporarily unable to consume messages, they will remain in the queue, waiting until the service is restored or until another active consumer takes over.

` public class MessageHandler : IQsMessageHandler<MyMessage>`   
` {`   
`     public Task<bool> Consumer(MyMessage myMessage)`   
`     {`   
`         //My Code here`   
`         return Task.FromResult(true);`   
`     }`   
` }`   

Consumer: [IQsMessageHandler Interface](https://github.com/Pavlo-0/QsMessaging/wiki/IQsMessageHandler-Interface)   

![image](https://github.com/user-attachments/assets/f2ba129c-0b67-4ed4-b903-f218e8d52bf3)

## When to Use:
To guarantee message delivery to another service.
This is applicable in most cases.
