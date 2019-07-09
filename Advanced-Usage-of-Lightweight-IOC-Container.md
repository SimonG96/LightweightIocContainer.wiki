This is an advanced usage guide of the Lightweight IOC Container.

## Bootstrapping container

The best way to instantiate the `IocContainer` is to create a `Bootstrapper` class. This `Bootstrapper` is there to instantiate the `IocContainer` as well as installing all the `IIocInstaller`s.  

Example `Bootstrapper`:

```c#
public class Bootstrapper
{
    public IIocContainer InstantiateContainer()
    {
        IIocContainer kernel = new IocContainer();

        return kernel.Install(new Installer());
    }
}
```

## Register types with [`IIocInstaller`s](IIocInstaller)

The easiest way to register classes with the `IocContainer` is to use [`IIocInstaller`s](IIocInstaller) and install them in the `Bootstrapper`.

Example `IIocInstaller`:

```c#
public class Installer : IIocInstaller
{
    public void Install(IIocContainer container)
    {
        container.Register(RegistrationFactory.Register<IFoo, Foo>());
    }
}
```

## Use [abstract factories](Abstract-factories) to resolve instances

Instead of using the `Resolve<>()` method to resolve instances from the `IocContainer` and thus needing an `IocContainer`-object, it is recommended to use [abstract factories](Abstract-factories) to resolve instances.

Example abstract factory:

```c#
public interface IFooFactory
{
    IFoo Create();
}
```

These factories are only created as interfaces and will be implemented by the `LightweightIocContainer`.
