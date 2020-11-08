In this tutorial you will find out how to create your first project in bare EGE library.

## Setup
First you must to do is create a project folder following [this tutorial](https://github.com/hexagon-engine/ege/blob/master/README.md).
Use `ege-scene;ege-geometry;ege-game;ege-gui;ege-asyncLoop;ege-resources;ege-event;ege-sfml;ege-loop;ege-profiler;ege-debug;ege-util;ege-main` as dependent modules. (See [dependencies](https://github.com/hexagon-engine/ege/wiki/Dependencies/))

Add a new file (main.cpp or something) to `src` folder.

## Creating your first blank window

To create window, place this code in your main file:

```c++
// includes
#include <ege/event/SystemWindow.h>
#include <ege/gui/GUIGameLoop.h>
#include <ege/gui/GUIScreen.h>
#include <ege/util.h>

// main function
int main(int argc, char* argv[])
{
  // Create a new instance of Game Loop.
  EGE::GUIGameLoop gameLoop;

  // Open a new window with size 300x300 and title "My First Window"
  gameLoop.setWindow(make<EGE::SFMLSystemWindow>(sf::VideoMode(300, 300), "My First Window!"));

  // Open a new GUI Screen on Game Loop.
  gameLoop.setCurrentGUIScreen(make<EGE::GUIScreen>(&gameLoop));

  // Set background color of window.
  gameLoop.setBackgroundColor(sf::Color(127, 127, 127));

  // Run the game.
  return gameLoop.run();
}
```

The first line creates a new *game loop*. The game loop is a structure, which manages game updates like event handling (mouse, keyboard etc.), updating your game logic (moving characters etc.) and rendering game (displaying it on the screen).

In the next line we are assigning new *window* to loop. When you start the game, the window will be displayed. We will draw our game in the window, but now we are creating simple, blank window.

The third line creates a new *GUI (Graphics User Interface) Screen*. It manages user interface handling (adding buttons, labels, text boxes etc.). When using *GUIGameLoop*, to display something in the window, you must have GUI Screen assigned to loop - otherwise we won't be able to display anything.

Next line sets window background color.

The last line starts the game loop. It performs all tasks, like event handling etc.. It will return some value to your operating system, which you can see using command line tools. It can be used by parent processes to find out whether its child process has failed to do its task (e.g if game crashes, the launcher can show some crash message).

Because all of the EGE code uses `std` smart pointers, it's required to wrap all pointers in std::*_ptr wrappers from <memory> header.

## Displaying something in the window
We will add a simple widget to the new GUI we opened previously:

```c++
// includes
#include <ege/event/SystemWindow.h>
#include <ege/gui/Label.h>
#include <ege/gui/GUIGameLoop.h>
#include <ege/gui/GUIScreen.h>
#include <ege/resources/ResourceManager.h>
#include <ege/util.h>

// create resource manager
class MyResourceManager : public EGE::ResourceManager
{
  public:
    // Reload our ResourceManager.
    virtual bool reload() override
    {
      // Set default font - it's used for widgets.
      setDefaultFont("font.ttf");

      // Return true to indicate success.
      return true;
    }
};

// main function
int main(int argc, char* argv[])
{
  // Create a new instance of Game Loop.
  EGE::GUIGameLoop gameLoop;

  // Open a new window with size 300x300 and title "My First Window"
  gameLoop.setWindow(make<EGE::SFMLSystemWindow>(sf::VideoMode(300, 300), "My First Window!"));

  // Assign a ResourceManager to loop. It will be automatically loaded at startup.
  gameLoop.setResourceManager(make<MyResourceManager>());

  // Create a new GUI Screen.
  auto guiScreen = make<EGE::GUIScreen>(&gameLoop);

  // Create a label.
  auto label = make<EGE::Label>(this);
  label->setString("Hello world");
  label->setPosition(EGE::Vec2d(10.f, 10.f));
  guiScreen->addWidget(label);

  // Open a new GUI Screen on Game Loop.
  gameLoop.setCurrentGUIScreen(guiScreen);

  // Set background color of window.
  gameLoop.setBackgroundColor(sf::Color(127, 127, 127));

  // Run the game.
  return gameLoop.run();
}
```
We end up with the following result:
TODO: image
(The cyan frame is for debug purposes only and will be removed in next releases).