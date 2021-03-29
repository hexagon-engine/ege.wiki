I assume that you have read the [First Project](https://github.com/hexagon-engine/ege/wiki/First-Project) tutorial and know the basics. In this tutorial you will learn how to define scene and add objects to it. The next important thing is creating custom `EventHandlers` to handle e.g keyboard events.  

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
guiScreen->addWidget(make<EGE::SceneWidget>(*guiScreen, scene));
```
No result will be visible as we didn't add any objects to scene.

## Adding Objects to Scene

## TODO: it changed when part system came on!

To add object to Scene, you must define an instance of SceneObject. We will use default SceneObject2D.
Add this code to add object to scene:
```c++
auto sceneObject = make<EGE::SceneObject2D>(scene, "myObject");
scene->addObject(sceneObject);
```
You will probably ask: "What is `myObject`?". So, I answer: It's *Type ID*. Every object must have Type ID. It's an unique identifier of specific object type. More information later, in **Creating Custom Objects** section. 
As you see, nothing is still displayed as we don't have any Renderer assigned to it. In Debug Mode, you may see a small rectangle that shows a bounding box of our object.

## Using Renderers
### Custom GameLoop
In many situations, placing everything in main() function is bad. For example, if we have very big amount of resources that we can't load at once. Fortunately, there is a way to handle loading in a better way. Just inherit from GUIGameLoop and override load() function:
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

### `ObjectRenderer`s
The SceneObject may have assigned the ObjectRenderer. It's an object which code can be shared between many objects. You must have exactly one renderer per SceneObject.
### Textured Renderer
The basic object renderer is a TexturedRenderer2D. It renders an object using specific texture. You can create and assign this renderer using this code:

```c++
auto renderer = make<EGE::TexturedRenderer2D>(*sceneObject);
renderer->setTextureName("bird.png");
sceneObject->setRenderer(renderer);
```

This code creates a renderer, sets texture name for renderer (`setTextureName`) and assigns a renderer to scene object (`setRenderer`). In this example we use a `bird.png` texture located in default location, `res`:  
TODO: image  
If we use a texture, we need also to load it when game starts. For this purpose, use `GUIResourceManager::registerTexture()`:

```c++
auto resourceManager = make<EGE::GUIResourceManager>();
// ...
resourceManager->registerTexture("bird.png");
```
If you run the code, you notice that the bird is very small and is not centered on screen. The scale we will discuss in later section, **Adding Camera**. To center the bird, you can just call `renderer->center()`:
```c++
auto renderer = make<EGE::TexturedRenderer2D>(*sceneObject);
renderer->setTextureName("bird.png");
renderer->center();
sceneObject->setRenderer(renderer);
```

### Custom Renderer
In many ways, the one type of object will be rendered in one way. But if we want to share some renderer code, we can create our custom `ObjectRenderer`:
```c++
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
    renderer.renderRectangle(sceneObject.getPosition().x - 5, sceneObject.getPosition().y - 5, 10, 10, sf::Color::Green, sf::Color::Red);
}
```
This code makes our renderer render a small rectangle with green fill and red outline at center of object. Also, in constructor we force using 2D SceneObjects as only them works with this renderer. To use your renderer with object, again use `setRenderer()`:

We can also use textures. Just get a texture from ResourceManager using `ResourceManager::getTexture()`. (...)
```c++
void MyObjectRenderer::render(EGE::Renderer& renderer) const
{
    EGE::SceneObject2D& sceneObject = (EGE::SceneObject2D&)m_sceneObject;
    auto texture = sceneObject.getOwner()->getLoop()->getResourceManager()->getTexture("bird.png");
    renderer.renderTexturedRectangle(sceneObject.getPosition().x - 5, sceneObject.getPosition().y - 5, 10, 10, texture->getTexture());
}
```
The strange chain of calls (`sceneObject.getOwner()->getLoop()->getResourceManager()->getTexture("bird.png");`) means something like this:  
```
Get Texture with name "bird.png" from Resource Manager of Game Loop of Scene to which the Scene Object is added
```
We must call getTexture() on texture because the texture may be an atlas texture, for which you will need to give atlas name of specified texture (but about that later).  

If you want, you can read more about `EGE::Renderer` [here](https://github.com/hexagon-engine/ege/tree/master/docs/modules/gfx/Renderer.md).

## Adding Camera
If you look at log, you can see some warnings like
```
EGE/STDERR W: 000F EGE/scene: Scene2D: no camera set, defaulting to {[0,0] 0x 0dg} transform.
```
This means that you do not have a camera assigned to scene (wow). The engine then tries to render something basing on default view. You can customize view using `CameraObject2D` object. That object is also a SceneObject; it must be added to Scene to be used as camera. Example code:

```c++
auto camera = make<EGE::CameraObject2D>(scene);
camera->setScalingMode(EGE::ScalingMode::Fit);
camera->setSize({100.0, 100.0});
scene->addObject(camera);
scene->setCamera(camera);
```

That code sets camera that is centered on (10, 10) and is zoomed 10x, what means that all objects are 10x bigger. The important thing is *scaling mode*. It determines in which way the camera will setup its view. There are following scaling modes:
* **None** - the camera is positioned using left top corner of window, the 1px on scene is equivalent to 1px on screen (until you add zoom)
* **Centered** -  the camera is positioned using center of window, the 1px on scene is equivalent to 1px on screen (until you add zoom)
* **Fit** - the camera is scaled so that the camera view covers the maximum area of screen. You must set the size of camera, using `CameraObject::setSize()`. The proportions are kept.
* **XLocked** - the camera is scaled to cover some specific amount of X area, defined by `CameraObject::setFOV()`. It's like *Fit*, but only in X coordinate. The proportions are kept.
* **YLocked** - the camera is scaled to cover some specific amount of Y area, defined by `CameraObject::setFOV()`. It's like *Fit*, but only in Y coordinate. The proportions are kept.
* **Scaled** - the camera view area is manually specified by `CameraObject::setSize()`. The proportions aren't kept.

![Comparison of EGE::CameraObject scaling modes](https://github.com/hexagon-engine/ege/blob/master/docs/camera_scaling_modes.png)  
In our example, the camera view covers the 100x100 scene area, that will be displayed in the biggest size that will fit on the screen.  
Note that the zoom is applied AFTER applying scaling modes, so the zoom will change camera view dimensions even if explicitly set, e.g if you set ScalingMode::Scaled, size to (100, 100) and zoom to (10), the actual view size will be (10, 10) in scene coordinates.

## Creating Custom Objects
Almost always you want to add some custom properties to SceneObjects. For example, you may want to add some collisions or animations. The good practice is to create a separate class for each object type and setup the object in constructor.

### Note about Type IDs
Type IDs are unique IDs that clearly identifies the object class. So you should be able to create that specific type of object basing only on Type ID. It's used when making client-server applications - multiplayer games. You have a registry which stores Type ID to class mappings. More in (Making Multiplayer Games...).

### Custom SceneObject
To create a simple own custom object, you should just inherit from specific SceneObject type, like SceneObject2D. It's just normal C++ class polymorphic:
```c++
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
```
The code creates a new `MyObject` that has the `MyObjectRenderer` assigned to each instance. Also, an initial position of the object is randomized.  
Now, we can use that template to create some identical (or based on oneself) objects:

```c++
for(int i = 0; i < 5; i++)
    scene->addObject(make<MyObject>(scene));
```

### Update
(...)
### Custom render
(...)
### moveTo
(...)
### (...)

## Handling keyboard and other system events using custom EventHandlers

There are some ways to handle keyboard events:
* Inheriting from GUIScreen and override on(Event)() functions - more suitable for custom GUI screens
* Inheriting from (Default)SystemEventHandler and registering it in GameLoop - more suitable for global events (like game keybinds)
The first way will be described in (More about User Interface...) chapter.

### `EGE::SystemEventHandler`
The basic class for creating event handlers is `EGE::SystemEventHandlers`. Again, you must to inherit this class:

```
class MyEventHandler : public EGE::SystemEventHandler
{
public:
    virtual void onMouseButtonPress(sf::Event::MouseButtonEvent& event) override
    {
        //...
    }
};
```

### EGE Singletons
The GameLoop object is referred from almost every place of code. To simplify the access, you can create singleton using `EGE_SINGLETON` macro:

```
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

```
int main(int argc, char* argv[])
{
    // Run the game. The instance of Game Loop is automatically created.
    return MyGameLoop::instance().run();
}
```

Creating new object may lead to crashes and **will be disabled in future versions of engine**.

Now you can place some code to event handler:
```
if(event.button == sf::Mouse::Left)
{
    // Add new object.
    auto scene = MyGameLoop::instance().scene;
    scene->addObject(make<MyObject>(scene));
}
```

The example code add a new instance of `MyObject` if an user clicks the screen using left mouse button (wow, you wouldn't guess)  
You can see [that file](https://github.com/hexagon-engine/ege/blob/master/ege/event/SystemEventHandler.h) to see all event handlers. They correspond to SFML events, so if you were dealing with SFML you should be able to do it :).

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
After this chapter you should now everything about creating objects, renderers and implementing event handlers.