**QsMessaging** is a .NET Core 8 library designed to work with RabbitMQ. It simplifies setting up messaging systems between services, providing a quick and easy way to integrate messaging into applications. QsMessaging abstracts most of the boilerplate code and common communication patterns, leaving a minimal interface that makes it easy and fast to use. It is ideal for projects where rapid messaging integration is needed without having to deal with the complexities of low-level message handling.


1. [Get Started](https://github.com/Pavlo-0/QsMessaging/wiki/Get-Started)
2. [Strategy "Messaging"](https://github.com/Pavlo-0/QsMessaging/wiki/Strategy-%22Messaging%22)
3. [Strategy "Request/Response"](https://github.com/Pavlo-0/QsMessaging/wiki/Strategy-%22Request-Response%22)
4. [Strategy "Message-Event"](https://github.com/Pavlo-0/QsMessaging/wiki/Strategy-%22Message%E2%80%90Event%22)
5. [Strategy "Event"](https://github.com/Pavlo-0/QsMessaging/wiki/Strategy-%22Event%22)

## Interfaces

[IQsMessaging Interface](https://github.com/Pavlo-0/QsMessaging/wiki/IQsMessaging-Interface)   
[IQsMessagingConnectionManager Interface](https://github.com/Pavlo-0/QsMessaging/wiki/IQsMessagingConnectionManager-Interface)   

## Handlers
[IQsMessageHandler Interface](https://github.com/Pavlo-0/QsMessaging/wiki/IQsMessageHandler-Interface)   
[IQsRequestResponseHandler Interface](https://github.com/Pavlo-0/QsMessaging/wiki/IQsRequestResponseHandler-TRequest,-TResponse-)   
[IQsEventHandler Interface](https://github.com/Pavlo-0/QsMessaging/wiki/IQsEventHandler-Interface)   

All handlers discovered by `QsMessaging` are registered in DI with a **Transient** lifetime.
Handlers fully support constructor injection, so you can inject scoped/singleton/transient application services.

[IQsMessagingConsumerErrorHandler Interface](https://github.com/Pavlo-0/QsMessaging/wiki/IQsMessagingConsumerErrorHandler-Interface)   
