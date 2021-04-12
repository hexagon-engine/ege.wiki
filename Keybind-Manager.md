In this tutorial you will learn how to use Keybind Manager to easily manage keybinds.

The base class for this is `KeybindManager` from `event` module.

## Setting up
Firstly, you need to create a new instance of `EGE::KeybindManager` class:

```c++
auto keybinds = make<EGE::KeybindManager>();
```

## Input
`KeybindManager` methods often use `Input` structure as argument. There are valid values for input:
* SFML `sf::Keyboard::Key`
* SFML `sf::Mouse::Button`
* SFML joystick ID and `sf::Joystick::Axis`
* SFML joystick ID and button ID
* SFML `sf::Mouse::Wheel`

## Keybind types
### Trigger
Triggers are called only when a button or key is *pressed*. They have no arguments. For joystick/wheel input, the trigger is called on every `up` (value > 0) move. The handler type is `void(void)`.

To add a trigger, use `KeybindManager::addTrigger(name, defaultKeybind, handler)`.

```c++
keybinds->addTrigger("place", sf::Mouse::Left, [scene, player] {
     EGE::SceneObject::cast<EGE::SceneObject2D>(scene->addNewObject("CLBlock"))->setPosition(player->getPosition());
});
```

### Switch
Switches are called when a button or key is pressed or released. They have an argument (`bool`) specifying if the event was press or release. For joystick/wheel input, pressed is 0 for value < 0.5, 1 otherwise. The handler type if `void(bool)`.

To add a switch, use `KeybindManager::addSwitch(name, defaultKeybind, handler)`:

```c++
keybinds->addSwitch("Down", sf::Keyboard::S, [player](bool p) { player->setMotion({player->getMotion().x, 1*p}); });
```

### Strength
Strength keybinds are used for joystick. They are called whenever an axis changes its value. The argument is a float which indicates axis value, in range -1 - 1. For non-joystick input, the value is 1 on press and 0 on release. The handler type is `void(float)`.

To add a strength keybind, use `KeybindManager::addStrength(name, defaultKeybind, handler)`:

```c++
keybinds->addStrength("move", EGE::Input{0, sf::Joystick::Axis::X}, [player](float val) {
    player->setMotion(val, player->getMotion().y);
});
```

## Handling keybind events
To make engine handle keybind events, just add the keybind manager as system event handler to `GUIGameLoop`:
```c++
loop.events<EGE::SystemEvent>().addHandler(keybinds);
```

## Changing keybinds
You can always change the input, which corresponds with a keybind, using its name:
```c++
setTrigger("trigger", sf::Keyboard::A);
setSwitch(...);
setStrength(...);
```

## Iterating on keybinds
It will be possible to iterate on KeybindManager, for creating "controls" screens.
[TODO]

For practical example, see `complexloader` test in `scene` module (TODO: link)