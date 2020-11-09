* `asyncLoop` - debug, loop, sfml
* `controller` - loop, scene
* `debug` - util
* `egeNetwork`  - controller, debug, gpo, gui, network, scene
* `event` - debug, loop, sfml
* `game` - gpo, gui, scene
* `geometry` - main
* `gfx` - loop, sfml, resources
* `gpo` - util
* `gui` - asyncLoop, debug, event, gfx, resources
* `loop` - util
* `network` - debug, loop, sfml
* `resources` - debug, sfml
* `scene` - controller, gfx, gpo, gui, tilemap
* `tilemap` - util
* `util` - main

For example, if you want to link `egeNetwork` and `scene`, you must also link `controller`, `loop`, `main`, `gui`, `tilemap`, `asyncLoop`, `event`, `resources`, `debug`, `network`, `gfx`, `sfml`, `gpo` and `util`.
