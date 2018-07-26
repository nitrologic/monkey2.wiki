_[[mojox:|mojox]]:[[mojox|mojox]].[[mojox.Console|Console]].ReadStdout_
##### Method ReadStdout:[[monkey:monkey.types.String|String]](  )
Reads process stdout.

If an empty string is returned, the process has finished.

This method may have to wait for stdout to become available, so should always be called on a fiber.
