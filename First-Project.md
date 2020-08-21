In this tutorial you will find out how to create your first project in bare EGE library.

## Setup
First you must to do is create a project folder following [this tutorial](https://github.com/hexagon-engine/ege/blob/master/README.md).
Use "gui;resources;syswindow;sysevent;loop;profiler" as dependent modules.

Add a new file (main.cpp or something) to `src` folder.

## Base Code
The code that every program must have, is an `int main()` function:

	int main(int argc, char* argv[])
	{
		return 0;
	}

## Creating your first blank window

To create window, you must place this code in your main file:

	#include <ege/gui/GUIGameLoop.h>
	#include <ege/syswindow/SystemWindow.h>

	int main(int argc, char* argv[])
	{
		EGE::GUIGameLoop gameLoop;
		gameLoop.setWindow(std::make_shared<EGE::SFMLSystemWindow>(sf::VideoMode(300, 300), "My First Window!"));
		gameLoop.setCurrentGUIScreen(std::make_shared<EGE::GUIScreen>(&gameLoop));
		gameLoop.setBackgroundColor(sf::Color(127, 127, 127));
		return gameLoop.run();
	}

The first line creates a new *game loop*. The game loop is a structure, which manages game updates like event handling (mouse, keyboard etc.), updating your game logic (moving characters etc.) and rendering game (displaying it on the screen).

In the next line we are assigning new *window* to loop. When you start the game, the window will be displayed. We will draw our game in the window, but now we are creating simple, blank window.

The third line creates a new *GUI (Graphics User Inteface) Screen*. It manages user interface handling (adding buttons, labels, text boxes etc.). When using *GUIGameLoop*, to display something in the window, you must have GUI Screen assigned to loop - otherwise we won't be able to display anything.

Next line sets window background color.

The last line starts the game loop. It performs all tasks, like event handling etc.. It will return some value to your operating system, which you can see using command line tools. It can be used by parent processes to find out whether its child process has failed to do its task (e.g if game crashes, the launcher can show some crash message).

Because all of the EGE code uses smart pointers, it's required to wrap all pointers in std::*_ptr wrappers from <memory> header.

## Displaying something in the window
TODO