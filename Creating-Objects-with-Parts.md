In this tutorial you will learn how to add and spawn a new SceneObject using part system.

You will need a Scene for add an object.

## Creating an object
You can define an object using a JSON file. You should place it in your resource folder (res).

## Part file structure
The objects files structure is as follows:
```
{
    "<typeId>": {
        "data": {
            "parts": [
                 <add parts here>
            ]
        }
    }
}
```

## Part definition
The part is defined using JSON object. Available global properties:
* **layer** (optional int, default 0) - The render layer (less is lower)
* **name** (required string) - Unique name of part. Can be used to refer to part in code (Currently cannot be really used).
* **type** (required string) - Part type. It defines how the part will be rendered. The full description can be found below.

## Using objects in code
To load objects in your game, you need to use SceneObjectRegistry. It is assigned to every Scene separately.
```
EGE::SceneObjectRegistry& registry = scene->getRegistry();
if(!registry.loadFromFile("<object JSON file, relative to resource folder>"))
    return 0;
```

## Creating objects
To create objects, just call:
```
scene->addNewObject("<typeId>");
```

## Part types
### Rectangle
The `Rectangle` part renders as rectangle.
* **fillColor** (optional Color, default black) - The fill color of part.
* **outlineColor** (optional Color, default black) - The outline color of part. It's always 1 pixel-width.
* **rect** (optional Rect, default [[0,0], [0,0]]) - The rectangle, relative to object position. Example:
```
"rect": {"pos": {"x": -8, "y": -8}, "size": {"x": 16, "y": 16}}
```

### Circle
The `Circle` part render as circle.
* **fillColor** (optional Color, default black) - The fill color of part.
* **outlineColor** (optional Color, default black) - The outline color of part. It's always 1 pixel-width.
* **pos** (optional Vec2, default [0, 0]) - The position, relative to object position. Example:
```
"pos": {"x": 10, "y": -10}
```
* **radius** (optional float, default 0) - The radius of circle, excluding outline.

### Textured
The `Textured` part renders a texture at specified position. It must be loaded in ResourceManager before.
* **pos** (optional Vec2, default [0, 0]) - The position, relative to object position. Example:
```
"pos": {"x": 10, "y": -10}
```
* **textureName** - The texture name as in ResourceManager (usually `res`-relative file name)
