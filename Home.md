# QsMessaging

**QsMessaging** is a .NET 8 messaging library for **RabbitMQ** and **Azure Service Bus** that provides a compact API for common service-to-service communication patterns. The goal of the project is to make typed messaging simple to add to worker services, background processes, and distributed applications without forcing transport-specific application code.

- Project site: https://pavlo-0.github.io/QsMessaging/
- GitHub repository: https://github.com/Pavlo-0/QsMessaging
- NuGet package: https://www.nuget.org/packages/QsMessaging/

> Azure Service Bus support is available behind the same public API, but is still in an early preview state.

## What the library supports

- Typed messages for queue-based processing
- Typed events for fan-out communication
- Typed request/response flows with correlation support
- Dependency injection friendly handlers
- Horizontal scaling with multiple consumer instances
- Consumer error interception hooks

## Getting started

1. [Get Started](https://github.com/Pavlo-0/QsMessaging/wiki/Get-Started)
2. [Strategy "Messaging"](https://github.com/Pavlo-0/QsMessaging/wiki/Strategy-%22Messaging%22)
3. [Strategy "Request/Response"](https://github.com/Pavlo-0/QsMessaging/wiki/Strategy-%22Request-Response%22)
4. [Strategy "Message-Event"](https://github.com/Pavlo-0/QsMessaging/wiki/Strategy-%22Message%E2%80%90Event%22)
5. [Strategy "Event"](https://github.com/Pavlo-0/QsMessaging/wiki/Strategy-%22Event%22)

## Key interfaces

- [IQsMessaging Interface](https://github.com/Pavlo-0/QsMessaging/wiki/IQsMessaging-Interface)
- [IQsMessagingConnectionManager Interface](https://github.com/Pavlo-0/QsMessaging/wiki/IQsMessagingConnectionManager-Interface)
- [IQsMessageHandler Interface](https://github.com/Pavlo-0/QsMessaging/wiki/IQsMessageHandler-Interface)
- [IQsRequestResponseHandler Interface](https://github.com/Pavlo-0/QsMessaging/wiki/IQsRequestResponseHandler-TRequest,-TResponse-)
- [IQsEventHandler Interface](https://github.com/Pavlo-0/QsMessaging/wiki/IQsEventHandler-Interface)
- [IQsMessagingConsumerErrorHandler Interface](https://github.com/Pavlo-0/QsMessaging/wiki/IQsMessagingConsumerErrorHandler-Interface)

All handlers discovered by `QsMessaging` are registered in DI with a transient lifetime and support constructor injection.
