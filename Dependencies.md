* `asyncLoop` - debug, loop, sfml
* `controller` - loop, scene
* `debug` - profiler, util
* `egeNetwork`  - controller, debug, gpo, gui, network, scene
* `event` - debug, loop, sfml
* `game` - gpo, gui, scene
* `geometry` - main
* `gfx` - loop, sfml, resources
* `gpo` - util
* `gui` - asyncLoop, event, gfx, profiler, resources
* `loop` - util
* `network` - debug, loop, sfml
* `profiler` - main, util
* `resources` - debug, sfml
* `scene` - controller, gfx, gpo, gui
* `util` - main

For example, if you want to link `egeNetwork` and `scene`, you must also link `controller`, `loop`, `debug`, `gpo`, `main`, `gui`, `asyncLoop`, `event`, `profiler`, `resources`, `debug`, `network`, `gfx`, `sfml`, `gpo` and `util`.
