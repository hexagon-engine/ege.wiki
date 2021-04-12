I assume that you have read the [First Project](https://github.com/hexagon-engine/ege/wiki/First-Project) tutorial and know the basics. In this tutorial you will learn how to define scene and add objects to it.

You will need additional header for this to work:
```c++
#include <ege/scene.h>
```

## Creating Scene
Creating Scene is simple. You must create a Scene and assign it to GUI Screen using SceneWidget. In our example we create a default 2D scene. Place this code after creating GUI Screen:
```c++
// Create new Scene.
auto scene = make<EGE::Scene2D>(&gameLoop);

// Setup scene to be displayed on GUI screen.
guiScreen->addNewWidget<EGE::SceneWidget>(scene);
```
No result will be visible as we didn't add any objects to scene.

## Custom GameLoop
In many situations, placing everything in main() function is bad. For example, if we have very big amount of resources that we can't load at once. There is a way to handle loading in a better way. Just inherit from GUIGameLoop and override load() function:
```c++
class MyGameLoop : public EGE::GUIGameLoop
{
public:
    virtual EGE::EventResult load() override;
};

EGE::EventResult MyGameLoop::load()
{
    // create window, open GUI, ...
    return EGE::EventResult::Success;
}
```
You should return EGE::EventResult::Success if everything succeeded, EGE::EventResult::Failure otherwise. The loading will be aborted immediately. Note that you must refer to `this` instead of `gameLoop` when calling game loop functions, e.g
```c++
gameLoop.openWindow(sf::VideoMode(300, 300), "My First Window!");
```
should be changed to
```c++
openWindow(sf::VideoMode(300, 300), "My First Window!");
```
In main() function, just place:
```c++
int main(int argc, char* argv[])
{
    // Create a new instance of Game Loop.
    MyGameLoop gameLoop;

    // Run the game.
    return gameLoop.run();
}
```

### EGE Singletons
The GameLoop object is referred from almost every place of code. To simplify the access, you can create singleton using `EGE_SINGLETON` macro:

```c++
// Game Loop
class MyGameLoop : public EGE::GUIGameLoop
{
public:
    EGE_SINGLETON(MyGameLoop);

    //...
};
```

To refer to singleton, simply write `MyGameLoop::instance()`.
I have also moved the `scene` variable from `load` from function to class body, to make it a class member. It allows other parts of code to refer to it using singleton.  

The important thing is to change the code in main() function to refer to singleton instead of creating a new object!

```c++
int main(int argc, char* argv[])
{
    // Run the game. The instance of Game Loop is automatically created.
    return MyGameLoop::instance().run();
}
```

Creating second singleton object directly may lead to crashes and **will be disabled in future versions of engine**

## Defining an Object
To define a new object, you will need an unique Type ID. Type IDs are unique IDs that clearly identifies the object class. This means that you can create a new instance of an object using only Type ID. It's useful when making client-server applications, like multiplayer games.

To add an object, you must first define it. There are 2 ways to do that:
* Part system
* Custom class

### Part system
Information about objects is stored in special structure, named `SceneObjectRegistry`. It stores information how to create object with specified Type ID. Each scene has its own registry. It can be loaded from file or populated programatically.

The file structure is very simple: it's just a JSON file, with a big object containing all definitions:
```json
{
    "CLBlock": {
        "data": {
            "parts": [
                {"name": "base", "layer": 1, "type": "Rectangle", "rect": {"pos": {"x": -8, "y": -8}, "size": {"x": 16, "y": 16}}, "fillColor": {"r": 1, "g": 1, "b": 0.5}},
                {"name": "base2", "layer": 0, "type": "Rectangle", "rect": {"pos": {"x": -16, "y": -16}, "size": {"x": 32, "y": 32}}, "fillColor": {"r": 1, "g": 0.5, "b": 1}}
            ]
        }
    },
    "CLPlayer": {
        "data": {
            "parts": [
                {"name": "base", "layer": 1, "type": "Rectangle", "rect": {"pos": {"x": -6, "y": -6}, "size": {"x": 1000, "y": 12}}, "fillColor": {"r": 0, "g": 1, "b": 0.5}},
                {"name": "base2", "layer": 0, "type": "Rectangle", "rect": {"pos": {"x": -8, "y": -8}, "size": {"x": 16, "y": 16}}, "fillColor": {"r": 0, "g": 0.5, "b": 1}}
            ]
        }
    }
}
```

The simplest object, that doesn't have any parts or anything, can be created in the following way:
```json
{
    "MyObject": {
        "data": {}
    }
}
```

To load the registry, you need to call `Scene::loadFromFile`. The argument is a file name, relative to your resource folder (usually `res`).
```c++
scene->getRegistry()->loadFromFile("objects.json");
```
The function returns `true` if loading succeeded, `false` otherwise. 

After that, you can just spawn the object using `Scene::addNewObject()`:
```c++
scene->addNewObject("MyObject");
```

More about registry format in the next article.

### Custom class
Almost always you want to add some custom properties to SceneObjects. For example, you may want to add some collisions or animations. The good practice is to create a separate class for each object type and setup the object in `onInit` function.

To create a simple own custom object, you should just inherit from specific `SceneObject` type and add an `EGE_SCENEOBJECT` macro on top of the object. This example creates a new `MyObject`, which randomizes position when added to the scene (**For randomizing, you will need an `<ege/util.h>` header included**).

```c++
class MyObject : public EGE::SceneObject2D
{
public:
    EGE_SCENEOBJECT("MyObject");

    MyObject(EGE::Scene& scene)
    : EGE::SceneObject2D(scene) {}

    virtual void onInit() override;
};

void MyObject::onInit()
{
    // Randomize position
    setPosition({EGE::Random::fastRandom().nextDoubleRanged(-50, 50),
                 EGE::Random::fastRandom().nextDoubleRanged(-50, 50)});
}
```

To allow using our object, you need to add it to `SceneObjectRegistry`:
```
scene->getRegistry()->addType2D<MyObject>();
```

Now, we can use that simple code to create some identical objects in randomized positions:

```c++
for(int i = 0; i < 5; i++)
    scene->addNewObject<MyObject>();
```

You should see some small cyan rectangles on the screen. The object is still not rendered as we didn't specify how it should do that.
We will learn that in the next article.

## Final result
So we have an object and we can add new object using mouse. The code (if someone wants):
```c++
#include <ege/event.h>
#include <ege/gui.h>
#include <ege/resources.h>
#include <ege/scene.h>
#include <ege/util.h>

// Object
class MyObject : public EGE::SceneObject2D
{
public:
    EGE_SCENEOBJECT("MyObject");

    MyObject(EGE::Scene& scene)
    : EGE::SceneObject2D(scene) {}

    virtual void onInit() override;
};

void MyObject::onInit()
{
    // Randomize position
    setPosition({EGE::Random::fastRandom().nextDoubleRanged(-50, 50),
                 EGE::Random::fastRandom().nextDoubleRanged(-50, 50)});
}

// Game Loop
class MyGameLoop : public EGE::GUIGameLoop
{
public:
    EGE_SINGLETON(MyGameLoop);

    virtual EGE::EventResult load() override;

    EGE::SharedPtr<EGE::Scene2D> scene;
};

// ^GUIGameLoop::load()
EGE::EventResult MyGameLoop::load()
{
    openWindow(sf::VideoMode(300, 300), "My Second Window!");

    //// Resource Manager ////
    auto resourceManager = make<EGE::GUIResourceManager>();
    resourceManager->registerDefaultFont("font.ttf");
    resourceManager->registerTexture("bird.png");
    setResourceManager(resourceManager);

    //// Scene ////

    // Create new Scene.
    scene = make<EGE::Scene2D>(this);
    if(!scene->getRegistry().loadFromFile("objects.json"))
        return EGE::EventResult::Failure;

    // Add some objects.
    for(int i = 0; i < 5; i++)
        scene->addNewObject("MyObject");

    //// GUI ////
    auto guiScreen = make<EGE::GUIScreen>(*this);

    // Setup scene to be displayed on GUI screen.
    guiScreen->addNewWidget<EGE::SceneWidget>(scene);

    // Add some overlay widget (HUD) to see if it works.
    auto label = guiScreen->addNewWidget<EGE::Label>();
    label->setString("Label");
    label->setPosition({10.0, 10.0});

    setCurrentGUIScreen(guiScreen);
    setBackgroundColor(sf::Color(127, 127, 127));
    return EGE::EventResult::Success;
}

// main function
int main(int argc, char* argv[])
{
    // Run the game. The instance of Game Loop is automatically created.
    return MyGameLoop::instance().run();
}
```
## Conclusion
After this chapter you should know everything about creating objects. The next article is [Creating Objects with Parts](https://github.com/hexagon-engine/ege/wiki/Creating-Objects-with-Parts).