**QsMessaging** _(Quick & Simple Messaging)_ is a .NET 8 library that wraps RabbitMQ, providing a fast and straightforward way to implement messaging between services. QsMessaging covers common communication scenarios and patterns, encapsulating most of the boilerplate code. This approach leaves only a minimal yet powerful interface, allowing for a quick and seamless start.

## Approach:
The sender can send a message to other services with a single line of code.
On the receiver side, an interface needs to be implemented. A handler class that implements this interface contains a method that gets called automatically when a message is delivered.
To determine the correct handler class, QsMessaging uses the message model’s type and namespace, which must match exactly.

![image](https://github.com/user-attachments/assets/515af00f-fccf-47fa-b995-3774850bd3a0)

To minimize code, QsMessaging automatically registers all necessary handlers in the Dependency Injection (DI) container, so you don’t need to worry about it. It also handles the RabbitMQ connection setup and manages all required subscriptions for you, ensuring everything works seamlessly without additional configuration.

## Start

1. You need to have instance of [RabbitMQ](https://www.rabbitmq.com/docs/download)
2. Setup nuget package for all instances involved in messaging [![NuGet](https://img.shields.io/nuget/v/QsMessaging.svg)](https://www.nuget.org/packages/QsMessaging/)   
`dotnet add package QsMessaging`
3. Register QsMessaging in you APP   
`// Pass RabbitMQ settings to AddQsMessaging`   
`builder.Services.AddQsMessaging(options =>`   
`{`   
    `options.RabbitMQ.Host = "Host";`   
    `options.RabbitMQ.UserName = "userName";`   
    `options.RabbitMQ.Password = "password";`   
    `options.RabbitMQ.Port = "5672";`   
`});`   
and  
`await host.UseQsMessaging();`

4. Choose strategy   
   
Most common:
[Strategy "Messaging"](https://github.com/Pavlo-0/QsMessaging/wiki/Strategy-%22Messaging%22)   
Alternative:
[Strategy "Event"](https://github.com/Pavlo-0/QsMessaging/wiki/Strategy-%22Event%22) , [Strategy "Message-Event"](https://github.com/Pavlo-0/QsMessaging/wiki/Strategy-%22Message%E2%80%90Event%22)




