This is a simple usage guide of the Lightweight IOC Container.

## Instantiate container

The easiest way to instantiate the `IocContainer` is to create an instance of it at the start of your application:

```c#
IocContainer container = new IocContainer();
```

## Register types with the container

To be able to resolve instances from the `IocContainer`, you need to register them first.  
There are multiple ways to accomplish this and the best solution depends on the complexity of your project.
In this simple usage guide we will only take a look at the most straightforward way that is to just register the interfaces and their classes with the `IocContainer`:

```c#
container.Register(new DefaultRegistration<IInterface>(typeof(IInterface), typeof(Implementation), Lifestyle.Transient));
```

To make this even easier there is a [`RegistrationFactory`](RegistrationFactory) that helps you create the `IRegistrationBase` you need:

```c#
container.Register(RegistrationFactory.Register<IInterface, Implementation>());
```

There are multiple [[lifestyles|Lifestyles]] available, make sure you choose the correct one for your need.

## Resolving instances

To resolve an instance with the `IocContainer`, do the following:

```c#
IInterface interface = container.Resolve<IInterface>();
```

## Disposing Container

When your application is finished make sure to dispose your `IocContainer`:

```c#
container.Dispose();
```
