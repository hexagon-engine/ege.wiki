In this tutorial you will learn how to add and spawn a new SceneObject using part system.

You will need a Scene for add an object.

## Creating an object
You can define an object using a JSON file. You need to place it in your resource folder (`res`).

## Part file structure
The objects file's structure is as follows:
```js
{
    "<typeId>": {
        <object data...>
    }
}
```

The object data may be inlined in the file:
```js
{
    "<typeId>": {
        "data": {
            <parts, defaults...>
        }
    }
}
```

Or moved into another file with `include`:
```js
// objects.json
{
    "<typeId>": {
        "include": "Player.json"
    }
}

// Player.json
{
    <parts, defaults...>
}
```

## Object definition
The Object may have following entries:
* **parts** (optional list) - A list of parts
* **defaults** (optional map) - The default properties that will be assigned to object (TODO: reference)

## Part definition
The part is defined using JSON object. Available global properties:
* **layer** (optional int, default 0) - The render layer (the parts with smaller layer number are covered by parts with greater)
* **name** (required string) - Unique name of part. Can be used to refer to part in code (Currently cannot be really used).
* **type** (required string) - Part type. It defines how the part will be rendered. The full description can be found below.

## Using objects in code
To load objects in your game, you need to load SceneObjectRegistry from file:
```c++
auto& registry = scene->getRegistry();
if(!registry.loadFromFile("<object JSON file, relative to resource folder>"))
    return 0;
```

If you want to "bind" some object from registry with code object, just use `addType<T>` like always:
```c++
registry->addType<Player>();
scene->addNewObject<Player>();
```

If you don't have derived type, you can still spawn these objects, you just don't need to call `addType`:
```c++
scene->addNewObject("Enemy");
```

## Part types
### Rectangle
A `Rectangle` part renders as rectangle.
* **fillColor** (optional Color, default black) - A fill color of a part.
* **outlineColor** (optional Color, default black) - An outline color of a part. It's always 1 pixel-width.
* **rect** (optional Rect, default `[[0, 0], [0, 0]]`) - The rectangle, relative to object position. Example:
```js
"rect": {"pos": {"x": -8, "y": -8}, "size": {"x": 16, "y": 16}}
```

### Circle
A `Circle` part render as circle.
* **fillColor** (optional Color, default black) - A fill color of a part.
* **outlineColor** (optional Color, default black) - A outline color of a part. It's always 1 pixel-width.
* **pos** (optional Vec2, default `[0, 0]`) - A position, relative to object position. Example:
```js
"pos": {"x": 10, "y": -10}
```
* **radius** (optional float, default 0) - A radius of the circle, excluding outline.

### Polygon
A `Polygon` part renders a (convex) polygon with specified vertexes.
* **vertexes** (required list, size must be >0): A list of vertexes (vectors), relative to object position.
* **fillColor** (optional Color, default black): A fill color of the part

### Textured
A `Textured` part renders a texture at specified position. It must be loaded in a ResourceManager before.
* **pos** (optional Vec2, default `[0, 0]`) - A position, relative to a object position. Example:
```js
"pos": {"x": 10, "y": -10}
```
* **textureName** - A texture name as in ResourceManager (usually a `res`-relative file name)

## The complete example

```js
// objects.json
{
    "Player": {
        "include": "Player.json"
    },
    "Enemy": {
        "data:": {
            "parts": [
                {"name": "bg",  "type": "RectanglePart", "rect": {"pos": [-5, -5], "size": [10, 10]}, "layer": 1, "fillColor": "#808080"},
                {"name": "bg2", "type": "RectanglePart", "rect": {"pos": [-10, -10], "size": [20, 20]}, "layer": 0, "fillColor": "#ff0000"}
            ]
        }
    }
}

// Player.json
{
    "parts": [
        {"name": "bg",  "type": "RectanglePart", "rect": {"pos": [-5, -5], "size": [10, 10]}, "layer": 1, "fillColor": "#808080"},
        {"name": "bg2", "type": "RectanglePart", "rect": {"pos": [-10, -10], "size": [20, 20]}, "layer": 0, "fillColor": "#00ff00"}
    ]
}
```
