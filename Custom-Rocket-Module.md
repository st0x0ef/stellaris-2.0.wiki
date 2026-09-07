Stellaris has a module system for the rocket. Learn how to create one !

## Creating the item

In stellaris, a module is simply an item that implements `RocketModule`.

In this interface you can find very useful methods that allow 
- to render new part on the rocket
- change the player offset
- change the rocket travel distance 
- set the rocket fuel
- add incompatibility between modules

We really recommend you to check the [RocketModule interface](https://github.com/st0x0ef/stellaris-2.0/blob/1.21.11-dev/common/src/main/java/org/exodusstudio/stellaris/common/modules/rocket/RocketModule.java) and some [modules exemples](https://github.com/st0x0ef/stellaris-2.0/tree/1.21.11-dev/common/src/main/java/org/exodusstudio/stellaris/common/items/modules/rocket).

## Registering a module

To register a module, you need to register your module item. 

But you also need to register the module itself.

Create a `ModModules` class and register your module

```java
public static final RegistrySupplier<YourModule> YOUR_MODULE = StellarisRegistries.ROCKET_MODULES.register(IdentifierUtils.id("your_module"), ItemsRegistry.YOUR_MODULE_ITEM);

```  


## Accessing the modules

**From an item**

We store the modules in a `DataComponent` named `ROCKET_MODULES` (accessible via `DataComponentsRegistry.ROCKET_MODULES` but you can use `ModuleUtils#getRocketModules` to get modules from an item stack

**From the rocket entity**

You can get the modules from the entity with `rocketEntityInstance.getEntityData().get(RocketEntity.ROCKET_MODULES)`
