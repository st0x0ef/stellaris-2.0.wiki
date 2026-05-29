Stellaris provide a tablet system with various application for the user to use. You can create custom application with our `ApplicationRegistry`

## Creating the Screen

First, you need a screen. The screen can be a simple `Screen` or an `AbstractContainerScreen`.

In your application screen, create a static method that we will use to open the application for the tablet.

⚠️ : this method change depending which class you are extending

**Screen**
When your application screen extends Screen, you can just return a new instance of your screen. You can also access an instance a MenuHolder that contains some useful variables. (Check it [here](https://github.com/st0x0ef/stellaris-2.0/blob/1.21.11-dev/common/src/main/java/org/exodusstudio/stellaris/client/screens/tablet/application/ApplicationRegistry.java#L107))

```java
    public static StatsApplicationScreen create(ApplicationRegistry.MenuHolder<MainTabletMenu> menuHolder) {
        return new StatsApplicationScreen(menuHolder.mainTabletScreen());
    }
``` 

**AbstractContainerScreen**

Here we don't return a screen because we need to open a menu from the server. Here we send a packet that will open the screen from the server.

 ```java
public static PlanetSelectionAppScreen create(ApplicationRegistry.MenuHolder<MainTabletMenu> menuHolder) {

        NetworkManager.sendToServer(new OpenMenuPacket("planet_selection"));
        return null;
    }
``` 

## Registering your app

Now that you have your app, you can create an `ModApplicationScreen` class that we will use to register our app.

```java

public class ModApplicationRegistry {

    public static ApplicationFactory<MainTabletMenu> YOUR_APP = ApplicationRegistry.register(
            Identifier.parse("your_namespace:applications/your_app"),
            new ApplicationFactory<>(
                    Component.translatable("application.your_namespace.your_app.name"),
                    Component.translatable("application.your_namespace.your_app.description"),
                    IdentifierUtils.id("icon/your_app"),
                    IdentifierUtils.id("icon/your_apphover"),
                    YourAppScreen::create
            )
    );


    public static void init() {

    }
}
``` 

Now you can call the init method in your mod's client main class.
