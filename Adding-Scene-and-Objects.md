I assume that you have read the [First Project](https://github.com/hexagon-engine/ege/wiki/First-Project) tutorial and know the basics. In this tutorial you will learn how to define scene and add objects to it. The next important thing is creating custom `EventHandlers` to handle e.g keyboard events.  

You will need additional header for this to work:
```
#include <ege/scene.h>
```

## Creating Scene
Creating Scene is simple. You must create a Scene and assign it to GUI Screen using SceneWidget. In our example we create a default 2D scene. Place this code after creating GUI Screen:
```
// Create new Scene.
auto scene = make<EGE::Scene2D>(&gameLoop);

// Setup scene to be displayed on GUI screen.
guiScreen->addWidget(make<EGE::SceneWidget>(*guiScreen, scene));
```
No result will be visible as we didn't add any objects to scene.

## Adding Objects to Scene
To add object to Scene, you must define an instance of SceneObject. We will use default SceneObject2D. To create an Object we need a Type ID. The Type ID is an unique identifier of specific object type. More information later, in Creating Custom Objects.
```
```
It won't still be displayed as we don't have any Renderer assigned to it.

## Using Renderers
### Custom GameLoop
In many situations, placing everything in main() function is bad. For example, if we have very big amount of resources that we can't load at once. Fortunately, there is a way to handle loading in a better way. Just inherit from GUIGameLoop and override load() function:
```
```
### Textured Renderer
## Adding Camera
## Creating Custom Objects
The Type ID ...
## Defining your own EventHandler
## Final result
## Conclusion