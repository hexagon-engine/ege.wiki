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

## Spawning an Object
To spawn an object with specified type, you will need 

## Creating Custom Objects
Almost always you want to add some custom properties to SceneObjects. For example, you may want to add some collisions or animations. The good practice is to create a separate class for each object type and setup the object in `onInit` function.

To add an object, you must first define it. There are 2 ways to do that:
* Part system (see [Creating Objects with Parts](https://github.com/hexagon-engine/ege/wiki/Creating-Objects-with-Parts))
* Custom class (described now)

### Custom SceneObject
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

Now, we can use that simple code to create some identical objects in randomized positions:

```c++
for(int i = 0; i < 5; i++)
    scene->addObject(make<MyObject>());
```

You should see some small cyan rectangles on the screen. The object is still not rendered as we didn't specify how it should do that.
We will learn that in the next article.

## Final result
So we have an object and we can add new object using mouse. The code (if someone wants):
```c++
// Includes
#include <ege/event.h>
#include <ege/gui.h>
#include <ege/resources.h>
#include <ege/scene.h>
#include <ege/util.h>

// Renderer
class MyObjectRenderer : public EGE::ObjectRenderer
{
public:
    MyObjectRenderer(EGE::SceneObject2D& sceneObject)
    : EGE::ObjectRenderer(sceneObject) {}

    virtual void render(EGE::Renderer& renderer) const override;
};

void MyObjectRenderer::render(EGE::Renderer& renderer) const
{
    EGE::SceneObject2D& sceneObject = (EGE::SceneObject2D&)m_sceneObject;
    auto texture = sceneObject.getOwner()->getLoop()->getResourceManager()->getTexture("bird.png");
    renderer.renderTexturedRectangle(sceneObject.getPosition().x - 5, sceneObject.getPosition().y - 5, 10, 10, texture->getTexture());
}

// Object
class MyObject : public EGE::SceneObject2D
{
public:
    MyObject(EGE::SharedPtr<EGE::Scene> scene);
};

MyObject::MyObject(EGE::SharedPtr<EGE::Scene> scene)
: EGE::SceneObject2D(scene, "MyObject")
{
    // Assign renderer to object.
    auto renderer = make<MyObjectRenderer>(*this);
    setRenderer(renderer);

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

// Event Handler
class MyEventHandler : public EGE::SystemEventHandler
{
public:
    virtual void onMouseButtonPress(sf::Event::MouseButtonEvent& event) override
    {
        if(event.button == sf::Mouse::Left)
        {
            // Add new object.
            auto scene = MyGameLoop::instance().scene;
            scene->addObject(make<MyObject>(scene));
        }
    }
};

// GameLoop ::load()
EGE::EventResult MyGameLoop::load()
{
    openWindow(sf::VideoMode(300, 300), "My First Window!");

    //// Event Handler ////
    addEventHandler(EGE::SystemEvent::getTypeStatic(), make<MyEventHandler>());

    //// Resource Manager ////
    auto resourceManager = make<EGE::GUIResourceManager>();
    resourceManager->registerDefaultFont("font.ttf");
    resourceManager->registerTexture("bird.png");
    setResourceManager(resourceManager);

    //// Scene ////

    // Create new Scene.
    scene = make<EGE::Scene2D>(this);

    // Add some objects.
    for(int i = 0; i < 5; i++)
        scene->addObject(make<MyObject>(scene));

    // Add camera to Scene.
    auto camera = make<EGE::CameraObject2D>(scene);
    camera->setScalingMode(EGE::ScalingMode::Fit);
    camera->setSize({100.0, 100.0});
    scene->addObject(camera);
    scene->setCamera(camera);

    //// GUI ////
    auto guiScreen = make<EGE::GUIScreen>(*this);

    // Setup scene to be displayed on GUI screen.
    guiScreen->addWidget(make<EGE::SceneWidget>(*guiScreen, scene));

    // Add some overlay widget (HUD) to see if it works.
    auto label = make<EGE::Label>(*guiScreen);
    label->setString("Label");
    label->setPosition({10.0, 10.0});
    guiScreen->addWidget(label);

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
After this chapter you should now everything about creating objects and renderers. The next article is [Creating Objects with Parts](https://github.com/hexagon-engine/ege/wiki/Creating-Objects-with-Parts).