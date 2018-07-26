_[[mojox:|mojox]]:[[mojox|mojox]].[[mojox.Action|Action]].Async_
##### Property Async:[[monkey:monkey.types.Bool|Bool]]
Action async flag.

If true (the default), then when the action is triggered the [[Triggered]] signal is run on a new fiber.

Note: Fiber are not supported in emscripten, so this property has no effect.
