The `IRegistrationBase` is a base interface for all registration classes that are used to register interfaces with the `IocContainer`.

It consists only of two properties:

```c#
/// <summary>
/// The name of the <see cref="IRegistrationBase"/>
/// </summary>
string Name { get; }
```

and

```c#
/// <summary>
/// The <see cref="Type"/> of the Interface that is registered with this <see cref="IRegistrationBase"/>
/// </summary>
Type InterfaceType { get; }
```

All of the following implementations of the `IRegistrationBase` can be easily created by the [`RegistrationFactory`](RegistrationFactory).

## `IDefaultRegistration<TInterface>`

This is the default registration that is used to register a `Type` for the interface it implements. `TInterface` is the `Type` of the interface.

In addition to the implemented properties from the [`IRegistrationBase`](IRegistrationBase) the `IDefaultRegistration` adds the following properties and methods:

- The Type that implements the `IRegistrationBase.InterfaceType` that gets registered
  
  ```c#
  Type ImplementationType { get; }
  ```

- The `Lifestyle` of the registered `Type`
  
  ```c#
  Lifestyle Lifestyle { get; }
  ```

- An `Action` that is invoked when an instance of the registered type is created
  
  ```c#
  Action<TInterface> OnCreateAction { get; }
  ```

- A method to pass the `OnCreateAction` to the `IDefaultRegistration`
  
  ```c#
  IDefaultRegistration<TInterface> OnCreate(Action<TInterface> action);
  ```

## `IMultitonRegistration<TInterface>`

The `IMultitonRegistration` is derived from the [`IDefaultRegistration`](IRegistrationBase#IDefaultRegistrationTInterface) and is used to register a `Type` that is of the [`Lifestyle.Multiton`](Lifestyles#lifestylemultiton).

It adds only one property to the already overridden ones, the `Type` of the multiton scope:

```c#
Type Scope { get; }
```

## `ITypedFactoryRegistration<TFactory>`

The `ITypedFactoryRegistration` is used to register an [abstract typed factory](abstract-factories) with the `IocContainer`. `TFactory` is the `Type` of the factory.

It consists of the implemented properties from the [`IRegistrationBase`](IRegistrationBase) and adds one property of its own, the class that contains the implemented abstract factory of this `ITypedFactoryRegistration`:

```c#
ITypedFactory<TFactory> Factory { get; }
```

The `TypedFactoryRegistration<TFactory>` class implements the `ITypedFactoryRegistration<TFactory>` interface and also handles the implementation of the abstract factories. Therefore it supplies the `CreateFactory()` method:

```c#
private void CreateFactory(IIocContainer container)
{

}
```

This is done by writing the IL code for the `Create()` methods manually that call the `IocContainer.Resolve()` method, as well as the `ClearMultitonInstance` method that calls the `IocContainer.ClearMultitonInstances<>()` method.

## `IUnitTestCallbackRegistration<TInterface>`

The `IUnitTestCallbackRegistration` is a special `IRegistrationBase` that allows to set a `ResolveCallback<TInterface>` as a callback that is called on `IIocContainer.Resolve<T>`. This can be useful if you for whatever reason need some special handling for unit tests.

The `ResolveCallback<TInterface>` looks like this:

```c#
public delegate TInterface ResolveCallback<out TInterface>(params object[] parameters);
```
